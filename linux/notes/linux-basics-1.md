# Основы Linux

**Linux** — семейство свободных операционных систем на основе одноимённого ядра, которое создал Линус Торвальдс в 1991 году. Код открыт, распространяется бесплатно; используется на серверах, ПК, Android, суперкомпьютерах и встраиваемых устройствах. Строго говоря, Linux — это ядро, а в быту так называют дистрибутивы вроде Ubuntu, Debian или Fedora.

**Командная оболочка** — это программа, которая принимает команды, введённые с клавиатуры, и передаёт их операционной системе для выполнения. Практически все дистрибутивы Linux поставляются с командной оболочкой из проекта GNU под названием `bash` — это улучшенная замена изначальной оболочки Unix.

## Базовые команды

```bash
~/study/notes$ date
ср 02 дек 2026 23:05:38 +05

~/study/notes$ cal
    Декабрь 2026      
Вс Пн Вт Ср Чт Пт Сб  
       1  2  3  4  5  
 6  7  8  9 10 11 12  
13 14 15 16 17 18 19  
20 21 22 23 24 25 26  
27 28 29 30 31

~/study/notes$ df -h
Файл.система   Размер Использовано  Дост Использовано% Cмонтировано в
tmpfs            1,4G         3,2M  1,4G            1% /run
/dev/nvme0n1p2   468G          45G  399G           11% /
tmpfs            3,5G         4,0K  3,5G            1% /dev/shm
efivarfs         268K         189K   75K           72% /sys/firmware/efi/efivars
none             1,0M            0  1,0M            0% /run/credentials/systemd-journald.service
none             1,0M            0  1,0M            0% /run/credentials/systemd-resolved.service
tmpfs            3,5G         8,0K  3,5G            1% /tmp
/dev/nvme0n1p1   1,1G          18M  1,1G            2% /boot/efi
tmpfs            715M         4,1M  711M            1% /run/user/1000

~ $ free -h
               total        used        free      shared  buff/cache   available
Mem:           7.2Gi       5.7Gi       226Mi        67Mi       1.6Gi       1.5Gi
Swap:          8.0Gi       2.2Gi       5.8Gi
```

**Ключи** (опции или флаги) — это дополнительные параметры команды, которые меняют её поведение. Обычно начинаются с `-` (короткие) или `--` (длинные).

Например, в команде `df -h` ключ `-h` (*human-readable*) выводит размеры в удобном человекочитаемом формате, а не в блоках/байтах.

## Данные о системе

Полезная команда для просмотра информации о системе — `inxi`:

```bash
~ $ inxi -Fz 
System:
  Kernel: 5.15.180-android13-8-00018-g9b2308ac0ad6-ab14563692 arch: aarch64
    bits: 64
  Console: pty pts/0 Distro: Android
Machine:
  Message: No machine data: try newer kernel. Is dmidecode installed? Try -M
    --dmidecode.
CPU:
  Info: 3x 4-core model: N/A bits: 64 type: MCP AMP
  Speed (MHz): avg: 614 min/max: 307:499/1805:2400:2630 cores: 1: 614 2: 614
    3: 614 4: 614 5: 614 6: 614 7: 614 8: 614
Graphics:
  Message: No ARM data found for this feature.
  Display: server: No display server data found. Headless machine?
    tty: 80x40
  API: N/A Message: No API data available in console. Headless machine?
  Info: Tools: No graphics tools found.
Audio:
  Message: No ARM data found for this feature.
Network:
  Message: No ARM data found for this feature.
Drives:
  Local Storage: total: 0 KiB used: 132.31 GiB
Partition:
  ID-1: / size: 2.66 GiB used: 2.66 GiB (100.0%) fs: n/a dev: /dev/dm-15
  ID-2: /cache size: 86.9 MiB used: 48 KiB (0.1%) fs: n/a dev: /dev/sda13
Swap:
  Alert: No swap data was found.
Sensors:
  Src: lm-sensors Missing: Required tool sensors not installed. Check
    --recommends
Info:
  Memory: total: N/A available: 7.23 GiB used: 5.71 GiB (79.0%)
  Processes: 2 Uptime: 34d 11h 31m Init: N/A Shell: Bash inxi: 3.3.41
```

## Завершение сеанса

Завершить сеанс работы с терминалом можно, закрыв окно терминала или выполнив команду `exit`.
