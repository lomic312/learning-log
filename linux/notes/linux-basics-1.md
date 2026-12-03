**Linux**
*Командная оболочка* - это программа, которая принимает команды, введенные с клавиатуры, и передаёт их операционной системе для выполнения. Практически все дистрибутивы Linux поставляются с командной оболочкой из проекта GNU, которая называется bash - это улучшенная замена изначальной оболочки Unix.


**Некоторые простые команды.**

lomic@lomic-MCLF-XX:~/study/notes$ date
ср 02 дек 2026 23:05:38 +05

```lomic@lomic-MCLF-XX:~/study/notes$ cal
    Декабрь 2026      
Вс Пн Вт Ср Чт Пт Сб  
       1  2  3  4  5  
 6  7  8  9 10 11 12  
13 14 15 16 17 18 19  
20 21 22 23 24 25 26  
27 28 29 30 31

lomic@lomic-MCLF-XX:~/study/notes$ df -h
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
```


Завершить сеанс работы с терменалом можно, закрыв терменал или использовать команду exit.
