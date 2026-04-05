# container04

IA2404 Yakovlev Vladyslav

## Цель работы.

Данная лабораторная работа призвана напомнить основные команды ОС Debian/Ubuntu. Также она позволит познакомиться с Docker и его основными командами.

## Задание.

Запустить контейнер Ubuntu, установить Web-сервер Apache и вывести в браузере страницу с текстом "Hello, World!".

## Ход работы

Открыть терминал в папке containers04 и выполнить команду:
```
docker run -ti -p 8000:80 --name containers04 ubuntu bash
```
- -ti : -t создать псевдотерминал, -i (interactive) держать ввод открытым, позволяет исполнять команды внутри контейнера
- p 8000:80 порт маппинг
- --name containers04 кастомное имя для контейнера
- ubuntu образ, ищется в кэше пк / тянется с docker hub
- bash - команда, исполняемая в контейнере

После выполнения команды был получен доступ к терминалу внутри контейнера.

В открывшемся окне были выполнены следующие команды:
```
apt update
```
-  обновляет все доступные пакеты в системе
```
apt install apache2 -y
```
- установить пакет apache2 (веб сервер)
- -y yes на все всплывающие вопросы
```
service apache2 start
```
- service утилита, которая позволяет управлять фоновыми программами

После выполнения команд был запущен веб сервер, доступный из машины-хоста по адресу 
```
http://localhost:8000
```
При открытии страницы в браузере, можно увидеть apache2 default page с надписью "it works" и краткой документацией.

Команда для просмотра списка html страниц apache сервера:
```
ls -l /var/www/html/
```
- ls список файлов в директории, -l long formatted
- /var/www/html/ default web root directory для Apache HTTP Server

Добавить с заменой содержимое в html файл сервера:
```
echo '<h1>Hello, World!</h1>' > /var/www/html/index.html
```
Теперь страница показывает hello, world!

```
cd /etc/apache2/sites-enabled/
```
- папка с файлами конфигурации apache2 webserver
```
cat 000-default.conf
```
```output
<VirtualHost *:80>
        # The ServerName directive sets the request scheme, hostname and port that
        # the server uses to identify itself. This is used when creating
        # redirection URLs. In the context of virtual hosts, the ServerName
        # specifies what hostname must appear in the request's Host: header to
        # match this virtual host. For the default virtual host (this file) this
        # value is not decisive as it is used as a last resort host regardless.
        # However, you must set it for any further virtual host explicitly.
        #ServerName www.example.com

        ServerAdmin webmaster@localhost
        DocumentRoot /var/www/html

        # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
        # error, crit, alert, emerg.
        # It is also possible to configure the loglevel for particular
        # modules, e.g.
        #LogLevel info ssl:warn

        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined

        # For most configuration files from conf-available/, which are
        # enabled or disabled at a global level, it is possible to
        # include a line for only one particular virtual host. For example the
        # following line enables the CGI configuration for this host only
        # after it has been globally disabled with "a2disconf".
        #Include conf-available/serve-cgi-bin.conf
</VirtualHost>
```
- просмотр файла конфигурации.
- ```<VirtualHost *:80>``` - слушать все на порте 80
-  ```ServerAdmin webmaster@localhost``` - емейл администратора сервера
- ```DocumentRoot /var/www/html``` корневая папка с html документами
- ```ErrorLog ${APACHE_LOG_DIR}/error.log / CustomLog ${APACHE_LOG_DIR}/access.log combined``` папки с логами

Просмотр списка контейнеров:
```
docker ps -a
```
- ```ps``` просмотр списка контейнеров (запущенных)
- ```-a``` - флаг all (также будут отображены неактивные контейнеры)
```
CONTAINER ID   IMAGE          COMMAND   CREATED          STATUS                          PORTS     NAMES
1fae5669cef3   ubuntu         "bash"    15 minutes ago   Exited (0) About a minute ago             containers04
74aa3a039ba7   containers03   "bash"    5 weeks ago      Exited (0) 5 weeks ago                    containers03
```

Удалить контейнер:
```
docker rm containers04
```


## Выводы.

1. Повторены базовые команды Ubuntu и работа с файлами.
2. Запущен Docker-контейнер, установлен Apache, создана страница «Hello, World!».
3. Изучены конфигурация Apache и управление контейнерами (ps, rm).