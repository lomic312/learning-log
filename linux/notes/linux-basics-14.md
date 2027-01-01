# Управление пакетами (`apt`, `dpkg`, `dnf`, `pacman`)

**Управление пакетами** (*package management*) — это система установки, обновления, поиска и удаления программного обеспечения в Linux.

Вместо ручного скачивания установщиков с разных сайтов в Linux почти весь софт ставится из **репозиториев** дистрибутива в виде **пакетов** (архивов с файлами программы, метаданными, списком зависимостей и сценариями настройки).

**Зависимости** (*dependencies*) — это готовые библиотеки и вспомогательные пакеты, которые уже написаны другими разработчиками и нужны вашей программе для работы. Чтобы программе не приходилось тащить в себе копии всех библиотек, пакет просто указывает их в списке зависимостей, а менеджер пакетов ставит их автоматически.

## Основные семейства и инструменты

Пакеты разных семейств дистрибутивов несовместимы друг с другом. Во многих системах инструменты делятся на два уровня:
- **низкоуровневые** (`dpkg`, `rpm`) — устанавливают и проверяют отдельные файлы пакетов, но **не умеют сами скачивать зависимости**;
- **высокоуровневые** (`apt`/`apt-get`, `dnf`) — работают с репозиториями, сами находят пакеты и автоматически подтягивают все нужные зависимости.

| Семейство / дистрибутивы | Формат | Низкоуровневый | Высокоуровневый |
| --- | --- | --- | --- |
| Debian, Ubuntu, Mint | `.deb` | `dpkg` | `apt` (в скриптах часто `apt-get`, `apt-cache`) |
| Fedora, RHEL, Rocky, AlmaLinux | `.rpm` | `rpm` | `dnf` (заменил устаревший `yum`) |
| Arch Linux, Manjaro | `.pkg.tar.zst` | — | `pacman` |

> **Когда использовать `apt`, а когда `apt-get`:**
> - **`apt`** — основной инструмент для повседневной работы человека в терминале (удобный вывод, прогресс-бар, подсказки).
> - **`apt-get` и `apt-cache`** — всё ещё применяются в bash-скриптах и `Dockerfile`, потому что формат их вывода гарантированно стабилен и не меняется между версиями.

## Основные операции с пакетами

### Работа с репозиториями

| Задача | Debian / Ubuntu (`apt`) | Fedora / RHEL (`dnf`) | Arch Linux (`pacman`) |
| --- | --- | --- | --- |
| Обновить индекс пакетов | `sudo apt update` | `sudo dnf check-update` | `sudo pacman -Sy` |
| Установить пакет | `sudo apt install имя` | `sudo dnf install имя` | `sudo pacman -S имя` |
| Удалить пакет | `sudo apt remove имя` | `sudo dnf remove имя` | `sudo pacman -R имя` |
| Удалить пакет вместе с конфигами / лишними зависимостями | `sudo apt purge имя` / `sudo apt autoremove` | `sudo dnf autoremove` | `sudo pacman -Rns имя` |
| Обновить всю систему | `sudo apt update && sudo apt upgrade` | `sudo dnf upgrade` | `sudo pacman -Syu` |

Перед установкой или обновлением в `apt` сначала обновляют локальный список пакетов (`sudo apt update`):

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

*(Если при обновлении нужно разрешать замену или удаление старых пакетов ради новых версий, используют `sudo apt full-upgrade`.)*

### Установка локальных файлов (`.deb` / `.rpm`)

Раньше скачанный файл ставили через низкоуровневый `sudo dpkg -i файл.deb` (или `sudo rpm -i файл.rpm`), но при нехватке зависимостей установка падала с ошибкой и приходилось чинить её через `sudo apt -f install`.

В современных системах локальный файл проще ставить прямо через высокоуровневый менеджер:
- `sudo apt install имя` (**без пути**) — ищет и скачивает пакет из официальных/подключённых репозиториев;
- `sudo apt install ./файл.deb` (**с путём** `./` или полным путём `/...`) — берёт сам `.deb`-файл локально с вашего ПК, а все недостающие зависимости при этом всё равно автоматически докачивает из репозиториев.

```bash
$ sudo apt install ./package.deb    # Debian / Ubuntu
$ sudo dnf install ./package.rpm    # Fedora / RHEL
```

> Префикс `./` нужен именно при установке локального файла (`apt install ./файл.deb`), чтобы `apt` понял, что это файл на диске, а не имя из репозитория. В `apt search` указывать `./` не нужно — команда ищет по базе репозиториев и воспринимает `./` просто как часть шаблона поиска.

## Поиск и инспекция пакетов

### Поиск и списки в `apt`

Для чтения и поиска `sudo` не требуется:

| Команда | Назначение |
| --- | --- |
| `apt search слово` | поиск пакетов по названию и описанию в репозиториях |
| `apt show имя` | подробные сведения о пакете (версия, размер, зависимости `Depends`, описание; аналог `apt-cache show`) |
| `apt list --installed` | список установленных в системе пакетов |
| `apt list --upgradable` | список пакетов, для которых есть обновления |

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

```bash
$ apt show python3
Package: python3
Version: 3.14.3-0ubuntu2
Depends: python3.14 (>= 3.14.3), libpython3-stdlib (= 3.14.3-0ubuntu2)
APT-Manual-Installed: no
APT-Sources: http://ru.archive.ubuntu.com/ubuntu resolute/main amd64 Packages
Description: interactive high-level object-oriented language (default python3 version)
...

$ apt list --installed
arc-theme/resolute,resolute,now 20221218-3 all [установлен]
bash/resolute,now 5.3-2ubuntu1 amd64 [установлен]
brltty/resolute,now 6.7-1ubuntu6 amd64 [установлен, автоматически]
python3-minimal/resolute,now 3.14.3-0ubuntu2 amd64 [установлен, автоматически]
...
```

*(Пометка `[установлен, автоматически]` означает, что пакет был поставлен не вами вручную, а подтянулся как зависимость для другого пакета — такие пакеты потом можно чистить через `sudo apt autoremove`, когда они больше никому не нужны.)*

> Если имя указывает на виртуальный пакет (например, `python` без цифры версии), `apt show python` (или `apt-cache show python`) сообщит об этом: `Package 'python' has no installation candidate` / `purely virtual`.

### Проверка установленных пакетов и файлов (`dpkg` / `rpm`)

| Задача | Debian / Ubuntu (`dpkg`) | Fedora / RHEL (`rpm`) |
| --- | --- | --- |
| Список всех установленных пакетов | `dpkg --list` (`dpkg -l`) | `rpm -qa` |
| Какие файлы установил пакет | `dpkg -L имя_пакета` | `rpm -ql имя_пакета` |
| Какому пакету принадлежит файл | `dpkg -S /путь/к/файлу` | `rpm -qf /путь/к/файлу` |

В выводе `dpkg --list` первые две буквы слева показывают желаемое и фактическое состояние пакета (`ii` — должен быть установлен и установлен):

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

## Современные репозитории и универсальные пакеты

### Сторонние репозитории и ключи подписи

Настройки репозиториев в Ubuntu/Debian хранятся в `/etc/apt/sources.list` и в отдельных файлах внутри `/etc/apt/sources.list.d/` (в современных системах всё чаще используется формат `.sources`). Для проверки подлинности пакетов сторонние репозитории вроде Docker или LibreWolf подключают вместе с GPG-ключом в `/etc/apt/keyrings/` (через параметр `signed-by` — устаревшая команда `apt-key` больше не используется).

### Универсальные форматы (`Snap`, `Flatpak`, `AppImage`)

Помимо классических `.deb` и `.rpm`, сегодня широко применяются форматы, которые не зависят от конкретного дистрибутива и работают в изолированном окружении (*sandbox*):

| Формат | Особенность | Примеры команд |
| --- | --- | --- |
| **Snap** | продвигается Canonical (Ubuntu), контейнер «всё в одном» (зависимости уже внутри), сам обновляется в фоне; настройки и данные программ лежат в **`~/snap`** | `sudo snap install имя`, `snap list`, `sudo snap remove имя` |
| **Flatpak** | популярен в большинстве настольных дистрибутивов (Fedora, Mint, Arch, Ubuntu через Flathub), удобен для свежих версий десктопных программ | `flatpak install имя`, `flatpak list`, `flatpak update` |
| **AppImage** | один переносимый исполняемый файл без установки в систему | `chmod +x App.AppImage && ./App.AppImage` |
