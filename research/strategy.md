## Стратегический вывод: замена pvs/vgs/lvs

### Контекст

Цель: снизить вероятность зависания агента в D-State при обработке событий по дискам и LVM.

### Результаты исследования

#### 1. Передача имени VG/LV в pvs/vgs/lvs — не помогает с дисками

Эксперименты показали: `vgs test-vg` и `lvs test-vg/research-lv` открывают **все** блочные устройства с `O_DIRECT` — точно так же, как `vgs` / `lvs` без аргументов. LVM всегда выполняет полный label_scan.

**Единственное улучшение**: targeted-запрос не берёт глобальный лок (`P_global`), только VG-лок. Это значимо: если другой процесс повис на глобальном локе, targeted-запрос не будет его ждать.

#### 2. `--devices` ограничивает диски, но ломает multi-PV VG

`--devices /dev/sdb` действительно ограничивает `openat()` только указанным устройством. Но для VG из нескольких PV это приводит к warning'ам о missing PV и атрибуту `partial` на VG. Для sds-node-configurator, где VG может состоять из нескольких PV, это проблема.

#### 3. Альтернативные источники покрывают 100% нужных полей

Комбинация `/etc/lvm/backup/` + `dmsetup` + udev database предоставляет **все** данные, которые агент читает из pvs/vgs/lvs, **без** обращений к блочным устройствам, без sysfs walk, без LVM-локов.

Проверено strace: dmsetup открывает только `/dev/mapper/control` (ioctl), backup — обычный файл, udev — tmpfs в `/run/udev/`.

### Рекомендуемая стратегия: гибридный подход

```
Основной путь чтения (zero D-State risk):
  /etc/lvm/backup/{vg-name}  →  PV/VG/LV метаданные (UUID, tags, размеры, тип, thin config)
  dmsetup status              →  runtime: DataPercent, MetadataPercent для thin pool
  dmsetup info                →  runtime: active/suspended, open count
  udev events + database      →  обнаружение PV (standalone), VG/LV имена, change notification

Контролируемый fallback (с защитой):
  pvs/vgs/lvs с --devices     →  только при startup / periodic reconciliation
                                  с таймаутом и ограничением по известным устройствам
```

### Что нужно реализовать

#### Парсер /etc/lvm/backup/

Формат текстовый, структурированный (похож на конфиг). Содержит:
- VG: id, tags, extent_size, status, flags, lock_type (для shared VG)
- PV: id, device (hint), dev_size, pe_count
- LV: id, status, flags, tags, segments (type, extent_count, thin_pool, device_id, metadata LV)

Нужно:
- Парсер формата (Go)
- Маппинг на существующие структуры PVData/VGData/LVData
- Вычисление VGSize (`Σ(pe_count) × extent_size × 512`) и VGFree
- Перечисление backup-файлов для получения списка VG

#### Обёртка над dmsetup

Для получения:
- `dmsetup status` → thin pool DataPercent/MetadataPercent
- `dmsetup info -c` → State (active/suspended), Open count

Нужно:
- Парсер вывода `dmsetup status` для thin-pool targets
- Парсер `dmsetup info -c`

#### Замена LVAttr

LVAttr — 10-символьная строка, синтезируемая LVM. Агент использует её для:
- Определения типа: thin pool (первый символ `t`), thin volume (`V`)
- Проверки активности (5-й символ `a`)

Вместо реконструкции LVAttr предлагается выделить семантические функции:
- `IsThinPool(lv)` → backup segment type == "thin-pool"
- `IsThinVolume(lv)` → backup segment type == "thin"
- `IsActive(lv)` → dmsetup info State == ACTIVE
- `IsWritable(lv)` → backup status contains "WRITE"

#### Обнаружение standalone PV

PV без VG не имеет backup-файла. Источники:
- udev event: `ID_FS_TYPE=LVM2_member`, `ID_FS_UUID`
- udevadm info: для cold-start перечисления

### Риски и митигация

| Риск | Вероятность | Митигация |
|------|------------|-----------|
| Backup-файл устарел (сбой LVM-операции) | низкая | Periodic reconciliation через pvs/vgs/lvs с --devices + таймаут |
| Формат backup изменится в новой LVM | низкая | Формат стабилен >10 лет; fallback на pvs/vgs/lvs |
| dmsetup status формат thin-pool | низкая | Формат задокументирован в kernel docs; fallback |
| Гонка: событие пришло, backup ещё не обновлён | средняя | Debounce уже есть в scanner; retry через 100-200ms |

### Порядок реализации

1. **Парсер backup** → читает /etc/lvm/backup/, заполняет PVData/VGData/LVData
2. **Обёртка dmsetup** → DataPercent, MetadataPercent, active state
3. **Новый fillTheCache** → backup + dmsetup вместо pvs/vgs/lvs
4. **Семантические функции** вместо LVAttr parsing
5. **Fallback** → pvs/vgs/lvs с --devices + таймаут для startup / periodic reconciliation
6. **Удаление** неиспользуемых полей (PVUsed, VGAttr, Origin, MovePv, MirrorLog, CopyPercent, ConvertLv)
