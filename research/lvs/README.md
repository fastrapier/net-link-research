## Поведение `lvs` с аргументами и фильтрами

### Окружение

Идентично vgs: VM с двумя PV (`/dev/sdb`, `/dev/sdc`) в VG `test-vg`, LV `research-lv` (32M), thin pool + thin LV.

LVM version: 2.03.16(2) (2022-05-18), ядро 6.8.0-107-generic (Ubuntu, aarch64).

### Что проверялось

| Вариант | Команда |
|---------|---------|
| Полный scan | `lvs --reportformat json --units b --nosuffix` |
| С VG/LV | `lvs test-vg/research-lv --reportformat json --units b --nosuffix` |
| С `--devices` | `lvs --devices /dev/sdb test-vg --reportformat json --units b --nosuffix` |

Каждый вызов обёрнут в `strace -e trace=openat -f -o /tmp/lvs-*.log`.

### Результаты: блочные устройства

| Вариант | Открытые блочные устройства (O_DIRECT) |
|---------|---------------------------------------|
| Полный scan | `/dev/sda`, `/dev/sda1`, `/dev/sda2`, `/dev/sdb`, `/dev/sdc`, `/dev/sdb` (повторно), `/dev/sdc` (повторно) |
| С VG/LV | **те же**: `/dev/sda`, `/dev/sda1`, `/dev/sda2`, `/dev/sdb`, `/dev/sdc`, `/dev/sdb`, `/dev/sdc` |
| С `--devices` | **только** `/dev/sdb` (дважды) |

**Вывод:** полностью аналогично `vgs` — передача имени LV не сужает набор дисков, только `--devices` это делает.

### Результаты: sysfs discovery

| Вариант | Обращений к `/sys/dev/block` |
|---------|------------------------------|
| Полный scan | 28 |
| С VG/LV | 28 |
| С `--devices` | 20 |

Аналогично vgs.

### Результаты: LVM-локи

| Вариант | Локи |
|---------|------|
| Полный scan | `P_global` (глобальный) + `V_test-vg` (VG) |
| С VG/LV | **только** `V_test-vg` (без глобального лока!) |
| С `--devices` | **только** `V_test-vg` (без глобального лока) |

Полностью аналогично vgs.

### Побочные эффекты `--devices`

Те же предупреждения о missing PV, что и для vgs. Данные LV возвращаются корректно (research-lv размещён на `/dev/sdb`).

### Итог

Поведение `lvs` идентично `vgs`:

| Параметр | Полный | С именем LV | С `--devices` |
|----------|--------|-------------|---------------|
| Диски: ограничены | нет | **нет** | **да** |
| sysfs: ограничен | нет | нет | частично |
| Глобальный лок | **да** | **нет** | **нет** |
| Полнота данных | полная | полная | partial VG |
