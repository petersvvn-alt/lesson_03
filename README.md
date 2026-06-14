# <center>TMS</center>

## <center>Home Work #3</center>

1. Создал директорию ``lesson_03`` в директории ``home_works`` из прошлого дз.
В директории ``lesson_03 ``создал ддиректорию available, в ней файлы app.conf, readme.md, app.log с произвольным содержимым
![alt text](images/image1-2.png)
2. В директории ``lesson_03`` создал директорию ``enabled``, в ней создал symlink на available/app.conf
![alt text](images/image3.png)
4. В директории lesson_03 создал директории ``logs`` и debug``
![alt text](images/image4-1.png)
5. Переместил файл ``available/app.log`` в директорию ``logs``, а в ``debug`` сделал hardlink на ``logs/app.log``
![alt text](images/image4-2.png)
6. Проверил что inode исходного файла и хардлинка совпадают
![alt text](images/image4-3.png)
7. Добавил к вашей ВМ дополнительный диск, он определился как /dev/sdb
![alt text](images/image6-1.png)
8. Проверил, что в спискке монтированных ФС нового диска нету
![alt text](images/image6-2.png)
9. Создал на новом диске ФС типа ext4
![alt text](images/image7.png)
10. Узнал UUID нового диска что бы прописать его в ``/etc/fstab``
![alt text](images/image8-1.png)
11. Прописал UUID в ``/etc/fstab`` примонтировав к ``/opt/application/``
12. Применяю изменения
![alt text](images/image8-3.png)
13. 
Скопировал ``/opt/application`` все содержимое ``lesson_03``. Сделать hardlink на файл ``home_works/lesson_03/available/readme.md`` в директории ``/opt/application`` (не получилось); затем сделать symlink на этот же файл
![alt text](images/image9.png)