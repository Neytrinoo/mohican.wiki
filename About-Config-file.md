# Из чего состоит config-файл

Конфиг файл состоит из однострочных и блочных инициализаций. 
Однострочная инициализация выглядит следующим образом:
```count_workflows: 5;```
Количество пробелов после двоеточия строго равно одному - это предотвратит стилевую вакханалию при настройке сервера.

Блочная инициализация выглядит так:
```
http {
    access_log /var/log/access_log.log;
    error_log /var/log/error_log.log;
    server {
        listen: 80;
        root: /data;
        access_log: /var/log/acces_server1_log.log;

        location = /products/ipad.html {
            root /data/products;
        }

        location ^~/products
    }
}
```

# Структура конфиг файла
До блочных инициали