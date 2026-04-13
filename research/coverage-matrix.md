## Матрица покрытия: поле → источник

Нужные поля определены по анализу кода `sds-node-configurator` (поля, реально читаемые агентом в production-логике).

### PV

| Поле | pvs | /etc/lvm/backup | udev database | Комментарий |
|------|-----|-----------------|---------------|-------------|
| PVName | `pv_name` | `device = "/dev/sdb"` (hint) | `DEVNAME=/dev/sdb` | В backup — hint, может устареть при перемещении. udev надёжнее. |
| VGName | `vg_name` | имя файла backup + VG block name | — (только для DM) | В backup — имя корневого блока. |
| PVSize | `pv_size` | `dev_size` (в секторах ×512) | — | Нужна конверсия секторов → байты. |
| PVUuid | `pv_uuid` | `id = "..."` внутри pv block | `ID_FS_UUID` | Оба источника дают одинаковый UUID. |
| VGTags | `vg_tags` | `tags = [...]` на уровне VG | — | Полностью доступно в backup. |
| VGUuid | `vg_uuid` | `id = "..."` на уровне VG | — | Полностью доступно в backup. |

**Покрытие:** 6/6 полей покрыты `/etc/lvm/backup/` + udev. Standalone PV (без VG): PVName и PVUuid — через udev (`ID_FS_TYPE=LVM2_member`, `ID_FS_UUID`). Остальные поля PV для standalone PV не нужны (VGName, VGTags, VGUuid пусты).

---

### VG

| Поле | vgs | /etc/lvm/backup | dmsetup | Комментарий |
|------|-----|-----------------|---------|-------------|
| VGName | `vg_name` | имя файла | dmsetup DM_NAME prefix | В backup — имя файла `/etc/lvm/backup/{vg_name}`. |
| VGUUID | `vg_uuid` | `id = "..."` корневого блока | `UUID` prefix (конкатенация) | В backup — прямое значение. В dmsetup — первая часть UUID. |
| VGTags | `vg_tags` | `tags = [...]` | — | Полностью доступно в backup. |
| VGShared | `vg_shared` | `lock_type = "..."` (если shared) | — | В backup: наличие поля `lock_type` = shared VG; отсутствие = local. |
| VGSize | `vg_size` | `extent_size × Σ(pe_count)` | — | Вычисляемое: extent_size × сумма pe_count всех PV. |
| VGFree | `vg_free` | вычисляемое | — | `VGSize - Σ(LV extent_count × extent_size)`. Нужен подсчёт по сегментам всех LV. |
| VGExtentSize | `vg_extent_size` | `extent_size` (в секторах ×512) | — | Прямое значение, нужна конверсия. |

**Покрытие:** 7/7 полей покрыты `/etc/lvm/backup/`. VGFree требует вычисления, но вся нужная информация есть.

---

### LV

| Поле | lvs | /etc/lvm/backup | dmsetup | sysfs DM | Комментарий |
|------|-----|-----------------|---------|----------|-------------|
| LVName | `lv_name` | имя блока в logical_volumes | DM_NAME suffix | dm/name suffix | В backup — прямое имя. В dmsetup — из `VG--LV` формата DM_NAME. |
| VGName | `vg_name` | имя файла / корневой блок | DM_NAME prefix | — | В backup — имя файла. |
| VGUuid | `vg_uuid` | `id` корневого блока VG | UUID prefix | dm/uuid prefix | В backup — прямое значение. |
| LVAttr | `lv_attr` | **частично**: status + flags + type | `Stat` + open count | suspended | **Сложное поле.** 10 символов, кодирующих тип/права/состояние. Реконструкция: позиции 1 (тип из segment type), 2 (из status R/W), 5 (active из dmsetup State), 7 (target type). Возможно для нужд агента (thin detection, active check). |
| LVSize | `lv_size` | `extent_count × extent_size` (секторы ×512) | `dmsetup table` sector count | /sys/block/dm-*/size | Вычисляемое из backup, или прямое из dmsetup table / sysfs. |
| PoolName | `pool_lv` | `thin_pool = "..."` в segment | — | — | Прямое значение для thin LV. |
| DataPercent | `data_percent` | — | **да**: `dmsetup status` thin-pool: `used_data/total_data` | — | Runtime. Только dmsetup. Формат: `N/M`, вычислять `N/M × 100`. |
| MetadataPercent | `metadata_percent` | — | **да**: `dmsetup status` thin-pool: `used_meta/total_meta` | — | Runtime. Только dmsetup. Формат: `N/M`, вычислять `N/M × 100`. |
| LvTags | `lv_tags` | `tags = [...]` | — | — | Полностью в backup. |
| ThinID | `thin_id` | `device_id = N` | — | — | Прямое значение в segment thin LV. |
| MetadataLv | `metadata_lv` | `metadata = "..."` в segment thin-pool | — | — | Прямое значение. |
| LVDmPath | `lv_dm_path` | конструируется: `/dev/mapper/VG--LV` | `dmsetup ls` | `/dev/block/MAJ:MIN` | Формат: `/dev/mapper/{vg_name_escaped}--{lv_name_escaped}`. |

**Покрытие:** 12/12 полей покрыты комбинацией `/etc/lvm/backup/` + `dmsetup`.

---

### Сводная таблица покрытия

| Источник | PV (6 полей) | VG (7 полей) | LV (12 полей) | D-State risk |
|----------|-------------|-------------|---------------|-------------|
| pvs/vgs/lvs | 6/6 | 7/7 | 12/12 | **высокий** |
| /etc/lvm/backup/ | 6/6 | 7/7 (VGFree — вычисляемое) | 10/12 (нет DataPercent, MetadataPercent) | **нет** |
| dmsetup | — | — | 4/12 (Size, DataPercent, MetadataPercent, DmPath) | **нет** |
| udev database | 2/6 (Name, UUID) | — | 2/12 (VGName, LVName) | **нет** |
| backup + dmsetup + udev | **6/6** | **7/7** | **12/12** | **нет** |

### Ключевой вывод

Комбинация `/etc/lvm/backup/` + `dmsetup` + udev database покрывает **100% нужных полей** без единого обращения к блочным устройствам и без LVM-локов.

---

### Особые случаи и ограничения

#### 1. LVAttr — реконструкция

Агент использует LVAttr для:
- Определения типа тома: thin (позиция 1 = `V`), thin pool (`t`), virtual (`v`)
- Проверки активности: позиция 5 = `a` (active)
- Target type: позиция 7 = `t` (thin)

Реконструкция из альтернативных источников:
- **Тип тома**: backup segment `type` → `"thin-pool"` = `t`, `"thin"` → `V`, `"striped"` / `"linear"` → `-`
- **Permissions**: backup `status` содержит `"READ"`, `"WRITE"` → `w` / `r`
- **Active**: `dmsetup info` State = ACTIVE → `a`; или sysfs `dm/suspended` = 0 → active
- **Open**: `dmsetup info` Open count > 0 → `o`
- **Target type**: `dmsetup table` type = `thin` / `thin-pool` / `linear`

Не нужно воспроизводить точную 10-символьную строку. Достаточно выделить семантически значимые проверки (thin detection, active check) в отдельные функции.

#### 2. Standalone PV (без VG)

Нет backup-файла. Источники:
- udev: `ID_FS_TYPE=LVM2_member`, `ID_FS_UUID` = PV UUID
- Этого достаточно для нужд агента (BlockDevice discoverer проверяет наличие PV по UUID)

#### 3. VGFree — вычисление

`VGFree = VGSize - Σ(все LV segment extent_count × extent_size)`

Все компоненты доступны в backup. Нужен парсер, который суммирует extent_count по всем сегментам всех LV (включая внутренние: tmeta, tdata, pmspare).

#### 4. Момент обновления backup

Backup обновляется **синхронно** с LVM-операциями. Это значит:
- После `lvcreate`/`lvremove`/`vgchange` файл уже обновлён
- Между операциями файл стабилен (нет гонок)
- При сбое операции backup может отличаться от реального состояния на диске → для этого есть `lvs`/`vgs` как fallback

#### 5. dmsetup status для thin pool

Формат строки thin-pool status:
```
VG--LV-tpool: START SIZE thin-pool TRANS_ID USED_META/TOTAL_META USED_DATA/TOTAL_DATA ... 
```
- DataPercent = `USED_DATA / TOTAL_DATA × 100`
- MetadataPercent = `USED_META / TOTAL_META × 100`
