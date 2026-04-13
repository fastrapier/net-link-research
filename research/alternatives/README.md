## Альтернативные источники LVM-данных

Исследование способов получить PV/VG/LV-информацию **без** вызова `pvs`/`vgs`/`lvs`, чтобы избежать `label_scan` и риска D-State.

### 1. `/etc/lvm/backup/{vg-name}`

LVM автоматически обновляет backup-файл при каждом изменении конфигурации VG (vgcreate, lvcreate, lvremove, vgchange, lvchange, etc.).

**Формат:** текстовый, парсируемый. Пример структуры:

```
test-vg {
    id = "Krk6pt-Cl0q-jw7h-4SGD-WRcQ-Uuyn-Z7JyOD"
    status = ["RESIZEABLE", "READ", "WRITE"]
    flags = []
    tags = ["test-tag"]
    extent_size = 8192                # в секторах (×512 = 4 MiB)

    physical_volumes {
        pv0 {
            id = "9fZsG4-QGep-xdO0-B2fC-wmhc-pzcf-iV6Ea2"
            device = "/dev/sdb"       # Hint only
            dev_size = 52428800       # в секторах
            pe_start = 2048
            pe_count = 6399
        }
    }

    logical_volumes {
        research-lv {
            id = "DT3Czw-MTIF-Yon8-BLS0-ZMEP-QJAa-jLDLyS"
            status = ["READ", "WRITE", "VISIBLE"]
            tags = ["lv-test-tag"]
            segment1 {
                type = "striped"      # linear, thin-pool, thin, etc.
                extent_count = 8
            }
        }

        thin-pool {
            segment1 {
                type = "thin-pool"
                metadata = "thin-pool_tmeta"   # → MetadataLv
                pool = "thin-pool_tdata"
            }
        }

        thin-lv {
            segment1 {
                type = "thin"
                thin_pool = "thin-pool"        # → PoolName
                device_id = 1                  # → ThinID
            }
        }
    }
}
```

**Доступные данные:**
- VG: id (UUID), tags, extent_size, status, flags, max_lv, max_pv, metadata_copies
- PV: id (UUID), device (hint), dev_size, pe_start, pe_count, status, flags
- LV: id (UUID), status, flags, tags, segments (type, extent_count, stripes)
- Thin pool: metadata LV, data LV, chunk_size, transaction_id
- Thin LV: thin_pool reference, device_id (ThinID)

**Чего нет:**
- Runtime-данные: DataPercent, MetadataPercent (нужен dmsetup)
- Active/Suspended state (нужен dmsetup или sysfs)
- VGFree — нужно вычислять: `(total_pe_count - used_pe_count) × extent_size`
- LVAttr — синтезируемое поле, нужна реконструкция из status/flags/type + runtime state
- Standalone PV (без VG) — нет backup-файла, нужен udev

**Безопасность:** чтение обычного файла с rootfs, zero D-State risk.

---

### 2. `dmsetup`

Работает через ioctl к `/dev/mapper/control` (device-mapper kernel module). **Не использует LVM label_scan, не берёт LVM-локи, не обращается к блочным устройствам.**

Проверено strace: единственный `openat` к "устройству" — это `/dev/mapper/control`.

#### Полезные команды

**`dmsetup ls`** — список DM-устройств:
```
test--vg-research--lv        (252:0)
test--vg-thin--lv            (252:5)
test--vg-thin--pool          (252:4)
test--vg-thin--pool-tpool    (252:3)
test--vg-thin--pool_tdata    (252:2)
test--vg-thin--pool_tmeta    (252:1)
```

**`dmsetup info -c`** — State, Open count, UUID:
```
Name                  Maj Min Stat Open Targ Event  UUID
test--vg-research--lv 252   0 L--w    0    1      0 LVM-Krk6pt...DT3Czw...
```
- `Stat`: L=Live, w=writable
- `UUID`: конкатенация VG UUID + LV UUID (без дефисов)

**`dmsetup status`** — runtime status, включая thin pool:
```
test--vg-thin--pool-tpool: 0 1024000 thin-pool 1 112/1024 0/8000 - rw no_discard_passdown queue_if_no_space - 256
```
- `112/1024` → MetadataPercent = 112/1024 ≈ 10.94%
- `0/8000` → DataPercent = 0/8000 = 0%

**`dmsetup table`** — mapping table:
```
test--vg-research--lv: 0 65536 linear 8:16 2048
test--vg-thin--lv: 0 204800 thin 252:3 1
```
- `65536` — размер в секторах (65536 × 512 = 32 MiB)
- `linear`, `thin`, `thin-pool` — тип маппинга

**Безопасность:** полностью безопасен, zero D-State risk.

---

### 3. sysfs для DM-устройств

DM-устройства — виртуальные, записи в `/sys/block/dm-*/` хранятся в памяти ядра модулем device-mapper.

```
/sys/block/dm-0/dm/name       → test--vg-research--lv
/sys/block/dm-0/dm/uuid       → LVM-Krk6pt...DT3Czw...
/sys/block/dm-0/dm/suspended  → 0
/sys/block/dm-0/size          → 65536  (в секторах)
```

**Важно:** sysfs для **физических** блочных устройств (`/sys/block/sdX/`) потенциально опасен — чтение может блокироваться, если диск в D-State. sysfs для DM-устройств — безопасен.

---

### 4. udev database (`udevadm info`)

Читает из `/run/udev/data/` (tmpfs, в памяти). Не обращается к блочным устройствам.

**Обнаружение PV:**
```
$ udevadm info --query=property /dev/sdb
ID_FS_TYPE=LVM2_member
ID_FS_UUID=9fZsG4-QGep-xdO0-B2fC-wmhc-pzcf-iV6Ea2
```

**Обнаружение DM-устройств (LV):**
```
DM_VG_NAME=test-vg
DM_LV_NAME=test-lv
DM_UUID=LVM-...
```

Полезно для:
- Обнаружения standalone PV (ID_FS_TYPE=LVM2_member) — единственный безопасный источник
- Cold-start перечисления всех LVM-устройств
- Получения PV UUID без pvs

**Ограничение:** udev database содержит только то, что udev rules записали. Нет tags, размеров VG, тонкой конфигурации LV.

---

### 5. Сводка безопасности

| Источник | label_scan | Блочные устройства | sysfs walk | LVM-локи | D-State risk |
|----------|-----------|-------------------|------------|----------|-------------|
| pvs/vgs/lvs (full) | **да** | **все** | **да (27-28)** | **глобальный + VG** | **высокий** |
| pvs/vgs/lvs (targeted) | **да** | **все** | **да (27-28)** | VG only | **средний** |
| pvs/vgs/lvs (--devices) | ограниченный | **1 устройство** | частично (19-20) | VG only | **ниже** |
| /etc/lvm/backup/ | нет | нет | нет | нет | **нет** |
| dmsetup | нет | нет | нет | нет | **нет** |
| sysfs (DM only) | нет | нет | нет | нет | **нет** |
| udev database | нет | нет | нет | нет | **нет** |
