# learning-log

Мой журнал обучения: конспекты, шпаргалки и сертификаты по Linux, DevOps и программированию.

## Структура

```text
learning-log/
├── linux/
│   ├── README.md
│   └── notes/
│       ├── linux-basics-01.md
│       ├── linux-basics-02.md
│       ├── linux-basics-03.md
│       ├── linux-basics-04.md
│       ├── linux-basics-05.md
│       ├── linux-basics-06.md
│       ├── linux-basics-07.md
│       ├── linux-basics-08.md
│       ├── linux-basics-09.md
│       ├── linux-basics-10.md
│       ├── linux-basics-11.md
│       ├── linux-basics-12.md
│       ├── linux-basics-13.md
│       └── linux-basics-14.md
├── git/
│   ├── README.md
│   └── notes/
│       └── git-basics-01.md
├── achievements/
│   ├── certificate.pdf
│   ├── Ветлугин Лев.pdf
│   └── Сертификат AvitoTech CTF 2026 — Лев Ветлугин.pdf
└── README.md
```

## Конспекты

### Linux

| # | Тема | Файл |
|---|---|---|
| 1 | Основы Linux, базовые команды и установка пакетов | [linux-basics-01.md](linux/notes/linux-basics-01.md) |
| 2 | Навигация по файловой системе (`pwd`, `cd`, `ls`, `tree`) | [linux-basics-02.md](linux/notes/linux-basics-02.md) |
| 3 | Исследование системы (`ls`, `file`, `less`, структура каталогов) | [linux-basics-03.md](linux/notes/linux-basics-03.md) |
| 4 | Операции с файлами и каталогами (`cp`, `mv`, `mkdir`, `rm`, `ln`) | [linux-basics-04.md](linux/notes/linux-basics-04.md) |
| 5 | Работа с командами (`type`, `which`, `man`, `info`, `alias`) | [linux-basics-05.md](linux/notes/linux-basics-05.md) |
| 6 | Перенаправление ввода-вывода, конвейеры и фильтры (`>`, `>>`, `2>`, `/dev/null`, `tee`) | [linux-basics-06.md](linux/notes/linux-basics-06.md) |
| 7 | Раскрытие, подстановки и экранирование (`echo`, `$(( ))`, `{ }`, `$( )`, кавычки) | [linux-basics-07.md](linux/notes/linux-basics-07.md) |
| 8 | Горячие клавиши, автодополнение и история команд (`clear`, `history`, `Ctrl+R`) | [linux-basics-08.md](linux/notes/linux-basics-08.md) |
| 9 | Права доступа и пользователи (`chmod`, `chown`, `sudo`, `umask`) | [linux-basics-09.md](linux/notes/linux-basics-09.md) |
| 10 | Процессы (`ps`, `top`, `jobs`, `kill`) | [linux-basics-10.md](linux/notes/linux-basics-10.md) |
| 11 | Окружение (`printenv`, `set`, `export`, `~/.bashrc`) | [linux-basics-11.md](linux/notes/linux-basics-11.md) |
| 12 | Редактор `vi` / `vim` | [linux-basics-12.md](linux/notes/linux-basics-12.md) |
| 13 | Настройка приглашения к вводу (`PS1`, ANSI-цвета) | [linux-basics-13.md](linux/notes/linux-basics-13.md) |
| 14 | Управление пакетами (`apt`, `dpkg`, `dnf`, `pacman`) | [linux-basics-14.md](linux/notes/linux-basics-14.md) |

### Git

| # | Тема | Файл |
|---|---|---|
| 1 | Основы Git: устройство, три состояния и первоначальная настройка | [git-basics-01.md](git/notes/git-basics-01.md) |

### В планах

- **Linux** — сети, поиск (`find`), архивы, регулярные выражения, `systemd`, bash-скрипты
- **Git** — ветвление, rebase, работа с удалёнными репозиториями
- **Docker** — контейнеры, образы, Dockerfile, Docker Compose
- **Python** — автоматизация, скрипты, работа с ОС и API
- **DevOps** — CI/CD, мониторинг, инфраструктура как код

## Сертификаты

- [Сертификат AvitoTech CTF 2026 — Лев Ветлугин](achievements/%D0%A1%D0%B5%D1%80%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%82%20AvitoTech%20CTF%202026%20%E2%80%94%20%D0%9B%D0%B5%D0%B2%20%D0%92%D0%B5%D1%82%D0%BB%D1%83%D0%B3%D0%B8%D0%BD.pdf)
- [Ветлугин Лев (PDF)](achievements/%D0%92%D0%B5%D1%82%D0%BB%D1%83%D0%B3%D0%B8%D0%BD%20%D0%9B%D0%B5%D0%B2.pdf)
- [certificate.pdf](achievements/certificate.pdf)

## Источники

- Уильям Шоттс — *«Командная строка Linux. Полное руководство»* (*The Linux Command Line*)
- Скотт Чакон, Бен Штрауб — *Pro Git*
