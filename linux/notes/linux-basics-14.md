# Управление пакетами (`apt`, `dpkg`, `rpm`, `dnf`)

**Управление пакетами** (*package management*) — это система установки, обновления, поиска и удаления программного обеспечения в Linux.

В отличие от ручного скачивания установщиков с разных сайтов, в Linux почти весь софт ставится из центральных **репозиториев** дистрибутива в виде **пакетов** (архивов с самой программой, метаданными и сценариями настройки).

## Основные семейства и инструменты

Пакеты разных дистрибутивов обычно несовместимы друг с другом. Чаще всего встречаются два основных формата — **`.deb`** (Debian/Ubuntu) и **`.rpm`** (Red Hat/Fedora), а инструменты делятся на два уровня:
- **низкоуровневые** (`dpkg`, `rpm`) — устанавливают и проверяют конкретные файлы пакетов, но **не умеют сами скачивать и разрешать зависимости**;
- **высокоуровневые** (`apt`/`apt-get`, `dnf`/`yum`) — работают с репозиториями, сами находят пакеты и автоматически подтягивают все нужные зависимости.

| Семейство / дистрибутивы | Формат | Низкоуровневый | Высокоуровневый |
| --- | --- | --- | --- |
| Debian, Ubuntu, Mint | `.deb` | `dpkg` | `apt`, `apt-get`, `aptitude` |
| Fedora, RHEL, CentOS, openSUSE | `.rpm` | `rpm` | `dnf` (в старых версиях `yum`) |

## Основные операции с пакетами

### Работа с репозиториями (высокий уровень)

| Задача | Debian / Ubuntu (`apt`) | Red Hat / Fedora (`dnf` / `yum`) |
| --- | --- | --- |
| Обновить список пакетов | `sudo apt update` | `sudo dnf check-update` |
| Установить пакет | `sudo apt install имя` | `sudo dnf install имя` |
| Удалить пакет | `sudo apt remove имя` | `sudo dnf remove имя` (`yum erase имя`) |
| Обновить установленные пакеты | `sudo apt update && sudo apt upgrade` | `sudo dnf upgrade` (`yum update`) |

На практике перед установкой всегда обновляют индекс пакетов (`sudo apt update`):

```bash
$ sudo apt update
Сущ:1 http://ru.archive.ubuntu.com/ubuntu resolute InRelease
Сущ:2 http://ru.archive.ubuntu.com/ubuntu resolute-updates InRelease
Сущ:3 http://security.ubuntu.com/ubuntu resolute-security InRelease
Пол:4 https://repo.librewolf.net librewolf InRelease [5 649 B]
Сущ:5 https://download.docker.com/linux/ubuntu resolute InRelease
...
Может быть обновлено 6 пакетов. Запустите «apt list --upgradable» для их показа.
```

> В отличие от классического `apt-get`, более современная команда `apt` удобнее для интерактивной работы в терминале: короче вывод, есть прогресс-бар и подсказки (например, `apt list --upgradable`). Для установки и удаления ей нужны права `sudo`, а вот для поиска и просмотра (`apt search`, `apt show`, `apt list`) — не нужны.

### Работа с локальными файлами (низкий уровень)

Если `.deb` или `.rpm` скачан вручную в виде отдельного файла:

| Задача | Debian / Ubuntu (`dpkg`) | Red Hat / Fedora (`rpm`) |
| --- | --- | --- |
| Установить / обновить из файла | `sudo dpkg -i файл.deb` | `sudo rpm -i файл.rpm` (обновление: `rpm -U файл.rpm`) |
| Список установленных пакетов | `dpkg --list` (или `dpkg -l`) | `rpm -qa` |

> `dpkg -i` не скачивает недостающие зависимости автоматически — при их нехватке он завершится с ошибкой (в `apt` после этого помогает `sudo apt -f install`, либо можно ставить локальный файл сразу через `sudo apt install ./файл.deb`).

## Поиск и информация о пакетах

### Поиск в репозиториях (`apt search`, `apt list`)

```bash
$ apt search docker
buildah/resolute 1.42.1+ds1-2build1 amd64
  CLI tool to facilitate building OCI images
crun/resolute 1.21-1ubuntu3 amd64
  lightweight OCI runtime for running containers
docker-buildx/resolute 0.30.1-0ubuntu1 amd64
  Docker CLI plugin for extended build capabilities with BuildKit
...
```

Команда `apt list` выводит все доступные пакеты (или только обновляемые с `--upgradable`, только установленные с `--installed`).

### Подробные сведения о пакете (`apt-cache show` / `apt show`)

Показывает версию, архитектуру, размер, зависимости (`Depends`) и описание пакета:

```bash
$ apt-cache show python3
Package: python3
Source: python3-defaults
Priority: important
Section: python
Version: 3.14.3-0ubuntu2
Depends: python3.14 (>= 3.14.3), libpython3-stdlib (= 3.14.3-0ubuntu2)
Description: interactive high-level object-oriented language (default python3 version)
...
```

Если имя пакета является лишь виртуальным (как `python` без цифры версии), `apt-cache show python` сообщит об этом: `N: Can't select versions from package 'python' as it is purely virtual`.

### Проверка установленных пакетов (`dpkg --list`)

`dpkg --list` выводит таблицу всех установленных в системе пакетов. Две первые буквы слева показывают желаемое и фактическое состояние (например, `ii` означает: должен быть установлен и успешно установлен):

```bash
$ dpkg --list
Desired=Unknown/Install/Remove/Purge/Hold
| Status=Not/Inst/Conf-files/Unpacked/halF-conf/Half-inst/trig-aWait/Trig-pend
||/ Name         Version                    Architecture Description
+++-============-==========================-============-===========================================
ii  apt          3.2.2ubuntu0.1             arm64        commandline package manager
ii  bash         5.3-2ubuntu1               arm64        GNU Bourne Again SHell
ii  coreutils    9.5-1ubuntu2+0.0.0~ubuntu25  all          coreutils meta package
...
```
