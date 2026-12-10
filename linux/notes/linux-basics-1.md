# Основы Linux

**Linux** — семейство свободных операционных систем на основе одноимённого ядра, которое создал Линус Торвальдс в 1991 году. Код открыт, распространяется бесплатно; используется на серверах, ПК, Android, суперкомпьютерах и встраиваемых устройствах. Строго говоря, Linux — это ядро, а в быту так называют дистрибутивы вроде Ubuntu, Debian или Fedora.

**Терминал** (эмулятор терминала) — это окно/программа, через которую пользователь вводит текстовые команды и видит результат их работы. Сам по себе терминал команды не понимает — он передаёт их командной оболочке.

**Командная оболочка** — это программа внутри терминала, которая принимает введённые команды и передаёт их операционной системе для выполнения. Практически все дистрибутивы Linux поставляются с командной оболочкой из проекта GNU под названием `bash` — это улучшенная замена изначальной оболочки Unix.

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

## Установка и поиск пакетов

В Linux программы (пакеты) обычно ставят не через скачанные с сайтов установщики, а из официальных репозиториев через **пакетный менеджер**. Установка и удаление программ затрагивают систему, поэтому выполняются с правами администратора через `sudo` (при вводе пароля символы в терминале не отображаются — это нормально).

Шпаргалка по основным дистрибутивам:

| Действие | Ubuntu / Debian (`apt`) | Fedora / RHEL (`dnf`) | Arch Linux (`pacman`) |
| --- | --- | --- | --- |
| Обновить базу и систему | `sudo apt update && sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` |
| Найти пакет | `apt search имя` | `dnf search имя` | `pacman -Ss имя` |
| Информация о пакете | `apt show пакет` | `dnf info пакет` | `pacman -Si пакет` |
| Установить пакет | `sudo apt install пакет` | `sudo dnf install пакет` | `sudo pacman -S пакет` |
| Удалить пакет | `sudo apt remove пакет` | `sudo dnf remove пакет` | `sudo pacman -Rns пакет` |

Перед установкой полезно обновить индекс пакетов (`sudo apt update` на Ubuntu/Debian) и проверить точное название через поиск, например для утилит из этих заметок (`inxi` и `tree`):

```bash
$ apt search tree           # поиск пакетов со словом tree
$ apt show inxi             # описание, версия и размер пакета
$ sudo apt install inxi tree
```

Если нужного пакета нет в стандартных репозиториях:
- в Ubuntu/Debian можно поставить скачанный `.deb`-файл через `sudo apt install ./файл.deb` (так подтянутся и зависимости);
- в Fedora/RHEL — `.rpm`-файл через `sudo dnf install ./файл.rpm`;
- в Arch есть пользовательский репозиторий **AUR** (часто ставят через помощники вроде `yay` или `paru`);
- также во многих дистрибутивах используют универсальные пакеты **Flatpak** (`flatpak search ...`, `flatpak install ...`) или **Snap** (в Ubuntu).

## Данные о системе

Полезная команда для просмотра информации о системе — `inxi` (не входит в базовый набор и ставится отдельно через пакетный менеджер):

```bash
~ $ inxi -Fz 
System:
  Kernel: 7.0.0-44-generic arch: x86_64 bits: 64
  Desktop: GNOME v: 50.1 Distro: Ubuntu 26.04.1 LTS (Resolute Raccoon)
Machine:
  Type: Laptop System: HUAWEI product: MCLF-XX v: M1010
    serial: <superuser required>
  Mobo: HUAWEI model: MCLF-XX-PCB v: M1010 serial: <superuser required>
    Firmware: UEFI vendor: HUAWEI v: 1.12 date: 04/09/2025
Battery:
  ID-1: BAT0 charge: 30.1 Wh (55.9%) condition: 53.8/55.2 Wh (97.4%)
    volts: 7.62 min: 7.64
CPU:
  Info: 8-core (4-mt/4-st) model: 12th Gen Intel Core i5-12450H bits: 64
    type: MST AMCP cache: L2: 7 MiB
  Speed (MHz): avg: 400 min/max: 400/4400:3300 cores: 1: 400 2: 400 3: 400
    4: 400 5: 400 6: 400 7: 400 8: 400 9: 400 10: 400 11: 400 12: 400
Graphics:
  Device-1: Intel Alder Lake-P GT1 [UHD Graphics] driver: i915 v: kernel
  Device-2: Sunwin HD Camera driver: uvcvideo type: USB
  Display: wayland server: X.Org v: 24.1.10 with: Xwayland v: 24.1.10
    compositor: gnome-shell driver: dri: iris gpu: i915
    resolution: 1920x1200~60Hz
  API: EGL v: 1.5 drivers: iris,swrast
    platforms: gbm,wayland,x11,surfaceless,device
  API: OpenGL v: 4.6 compat-v: 4.5 vendor: intel mesa v: 26.0.8-1ubuntu0.3
    renderer: Mesa Intel Graphics (ADL GT2)
  Info: Tools: api: eglinfo,glxinfo x11: xdriinfo, xdpyinfo, xprop, xrandr
Audio:
  Device-1: Intel Alder Lake PCH-P High Definition Audio
    driver: sof-audio-pci-intel-tgl
  API: ALSA v: k7.0.0-44-generic status: kernel-api
  Server-1: PipeWire v: 1.6.2 status: active
Network:
  Device-1: Intel Alder Lake-P PCH CNVi WiFi driver: iwlwifi
  IF: wlp0s20f3 state: up mac: <filter>
  IF-ID-1: docker0 state: down mac: <filter>
Bluetooth:
  Device-1: Intel AX201 Bluetooth driver: btusb type: USB
  Report: hciconfig ID: hci0 state: up address: <filter> bt-v: 5.2
Drives:
  Local Storage: total: 476.94 GiB used: 45.47 GiB (9.5%)
  ID-1: /dev/nvme0n1 vendor: Western Digital model: WD PC SN740
    SDDPNQD-512G-1127 size: 476.94 GiB
Partition:
  ID-1: / size: 467.35 GiB used: 45.45 GiB (9.7%) fs: ext4 dev: /dev/nvme0n1p2
  ID-2: /boot/efi size: 1.05 GiB used: 17.3 MiB (1.6%) fs: vfat
    dev: /dev/nvme0n1p1
Swap:
  ID-1: swap-1 type: file size: 4 GiB used: 448 KiB (0.0%) file: /swap.img
Sensors:
  System Temperatures: cpu: 35.0 C mobo: N/A
  Fan Speeds (rpm): cpu: 1740
Info:
  Memory: total: 8 GiB note: est. available: 6.98 GiB used: 3.64 GiB (52.2%)
  Processes: 342 Uptime: 1h 1m Shell: Bash inxi: 3.3.40
```

## Завершение сеанса

Завершить сеанс работы с терминалом можно, закрыв окно терминала или выполнив команду `exit`.
