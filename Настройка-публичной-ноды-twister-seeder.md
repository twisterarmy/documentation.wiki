Публичная нода [twister-seeder](https://github.com/miguelfreitas/twister-seeder) - служебный сервис для поддержки сетевой инфраструктуры [twister-core](https://github.com/miguelfreitas/twister-core), включающий в себя поисковый сервер доступных нод twisterd и DNS сервер, служащий для их ретрансляции новым узлам, которые впервые подключаются к сети twister.

Оригинальное описание из официального блога twister.net.co ([архив](http://web.archive.org/web/20150318175101/http://twister.net.co/?p=410))  

> DNS Seeders When twisterd is executed for the first time, it must locate some initial nodes to join the peer-to-peer network. twister, like Bitcoin, does that by trying a couple of special DNS servers (seeders) which provide an updated list of known peers. Currently twisterd is configured to try 4 different DNS Seeders but 3 of them depend on twister.net.co domain by Godaddy’s infrastructure. Some countries are known to have attacked this domain in order to prevent twister’s initial bootstrapping.
> 
> How one may help? If you have a 24×7 linux machine and you are able to add an special NS record to your domain, please consider running twister-seeder. Then let me know (@mfreitas) and I will add your domain to the code base.

В данной статье будет рассмотрен процесс организации **публичной** ноды twister-seeder, ее запуск и тестирование.

### Структура адресации

### Подготовка операционной системы

### Установка

### Запуск

### Решение проблем

### Ссылки

[Help decentralize twister even more!](http://web.archive.org/web/20150318175101/http://twister.net.co/?p=410)