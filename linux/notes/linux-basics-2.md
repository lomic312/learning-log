*Навигация*

Первое что стоит изучить в linux это навигация по системе:

pwd - выводит название текущего рабочего каталога\
cd - переход в другой каталог\
ls - выводит содержимое каталога

*Текущий рабочий каталог*

Каталог в котором мы находимся, называется текущий рабочий каталог, который можно вывести командой pwd (print working directory) 
```
~/study/notes$ pwd
/home/lomic/study/notes
```
Перечисление содержимого каталога 
```
root@localhost:/# tree -L 1                           .                                                     ├── apex                                              ├── bin -> usr/bin                                    ├── boot                                              ├── data                                              ├── dev                                               ├── etc                                               ├── home                                              ├── lib -> usr/lib                                    ├── linkerconfig                                      ├── media
├── mnt                                               ├── odm                                               ├── opt                                               ├── proc                                              ├── product                                           ├── root                                              ├── run                                               ├── sbin -> usr/sbin
├── srv                                               ├── sys                                               ├── system
├── system_ext                                        ├── tmp                                               ├── usr                                               ├── var
└── vendor                                                                                                  27 directories, 0 files
```                               