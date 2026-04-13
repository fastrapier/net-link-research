## Поведение `vgs` с аргументами и фильтрами

### Окружение

```
sdb   8:16  0  25G  0 disk   PV в test-vg
sdc   8:32  0  10G  0 disk   PV в test-vg
```
VG: `test-vg` (2 PV: `/dev/sdb` + `/dev/sdc`), LV: `research-lv` (32M), thin pool + thin LV.

LVM version: 2.03.16(2) (2022-05-18), ядро 6.8.0-107-generic (Ubuntu, aarch64).

### Что проверялось

| Вариант | Команда |
|---------|---------|
| Полный scan | `vgs --reportformat json --units b --nosuffix` |
| С именем VG | `vgs test-vg --reportformat json --units b --nosuffix` |
| С `--devices` | `vgs --devices /dev/sdb test-vg --reportformat json --units b --nosuffix` |

Каждый вызов обёрнут в `strace -e trace=openat -f -o /tmp/vgs-*.log`.

### Результаты: блочные устройства

| Вариант | Открытые блочные устройства (O_DIRECT) |
|---------|---------------------------------------|
| Полный scan | `/dev/sda`, `/dev/sda1`, `/dev/sda2`, `/dev/sdb`, `/dev/sdc`, `/dev/sdb` (повторно), `/dev/sdc` (повторно) |
| С именем VG | **те же**: `/dev/sda`, `/dev/sda1`, `/dev/sda2`, `/dev/sdb`, `/dev/sdc`, `/dev/sdb`, `/dev/sdc` |
| С `--devices` | **только** `/dev/sdb` (дважды) |

**Вывод:** передача имени VG **не уменьшает** набор сканируемых дисков. Только `--devices` ограничивает прямые обращения к блочным устройствам.

### Результаты: sysfs discovery

| Вариант | Обращений к `/sys/dev/block` |
|---------|------------------------------|
| Полный scan | 27 |
| С именем VG | 27 |
| С `--devices` | 19 |

Discovery через sysfs при указании имени VG **не уменьшается**. С `--devices` немного сокращается (19 vs 27).

### Результаты: LVM-локи

| Вариант | Локи |
|---------|------|
| Полный scan | `P_global` (глобальный) + `V_test-vg` (VG) |
| С именем VG | **только** `V_test-vg` (без глобального лока!) |
| С `--devices` | **только** `V_test-vg` (без глобального лока) |

**Важно:** передача имени VG убирает глобальный лок `P_global`. Это значимое улучшение: если другой LVM-процесс завис на глобальном локе (например, при полном scan), targeted-запрос с именем VG не будет на нём ждать. Но если завис процесс с VG-локом для той же VG, проблема остаётся.

### Побочные эффекты `--devices`

При указании `--devices /dev/sdb` для VG, состоящей из двух PV (`/dev/sdb` + `/dev/sdc`), LVM выдает предупреждение:
```
WARNING: Couldn't find device with uuid lqOJvw-dQdY-qwfq-gd0x-XvZk-aOPk-Ie8h5Y.
WARNING: VG test-vg is missing PV lqOJvw-dQdY-qwfq-gd0x-XvZk-aOPk-Ie8h5Y (last written to /dev/sdc).
```
VG-атрибуты меняются с `wz--n-` на `wz-pn-` (partial). Данные возвращаются, но неполные.

### Итог

| Параметр | Полный | С именем VG | С `--devices` |
|----------|--------|-------------|---------------|
| Диски: ограничены | нет | **нет** | **да** |
| sysfs: ограничен | нет | нет | частично |
| Глобальный лок | **да** | **нет** | **нет** |
| Полнота данных | полная | полная | partial VG |
