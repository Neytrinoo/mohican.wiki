# Из чего состоит config-файл

Конфиг файл состоит из однострочных и блочных свойств. 
Однострочное свойство выглядит следующим образом:
```property_name: property_value;```
Количество пробелов после двоеточия строго равно одному - это предотвратит стилевую вакханалию при настройке сервера.

Блочные свойства выглядят так:
```
block1_name <some_settings> {
    property1_name: property_value1;
    property2_name: property_value2;

    block2_name {
        property1_name: property_value1;
    }
}
```
Количество пустых строк между свойствами (как блочными, так и однострочными) не ограничено. Если какое-то однострочное свойство во вложенном блоке имеет такое же имя, что и в его блоке-родителе, то для него перезапишется это свойство. 


# Пример config-файла

```
count_workflows: 5;
access_log: /var/log/access_log.log;

http {
    error_log: /var/log/error_log.log;

    server {
        listen: 80;
        root: /data;
        access_log: /var/log/acces_server1_log.log;

        location = /ipad_pro.html {
            root: /apple/ipads;
        }

        location ^~ /sales/ {
            add_root: /sales;
            error_log: /var/log/sales_log.log;
        }

        location ~ /iphone[0-9].html {
            root: /apple/iphones;
        }

        location *= /imac_pro.html {
            root: /apple/ipad_pro;
        }
    }
}
```
Требуют пояснения некоторые моменты. Модификатор *, который показывает, что url нечувствителен к регистру, можно поставить в дополнение к любому из других спецификаторов. При этом он обязательно должен следовать до всех остальных:

```location *~ /[a-z][0-9].jpg``` - валидно<br>
```location =* /login.html``` - не валидно

Поля ```access_log``` и ```error_log``` показывают, в какой файл будут записываться логи. Их можно переопределить внутри каждого блока server и location.
Если в блоке ```location``` указано свойство ```root```, то для текущего url'а root-папка родительского блока заменится. Но можно указать поле ```add_root```. В таком случае следующий за этим полем путь добавится к родительскому.