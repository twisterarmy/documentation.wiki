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

### Частые вопросы 

Q. Нужна ли отдельная установка twister-seeder наряду с twister-core и выполняет ли twister-core ту же функцию?  
A. twister-seeder является отдельной сервисной службой. Это менее ресурсоемкое ПО, выполняющее принципиально другие задачи, подобно bitcoin-seeder и bitcoin-core, где первый осуществляет сетевую маршрутизацию, а второй - является кошельком для приватного ключа twister-core а также набором инструментов для обмена сообщениями.

Original answer by @miguelfreitas

> It does:
> - it is a crawler of all the known peers,
> - it keeps track of the uptime/availability of each peer
> - it ranks peers from the most available to the least
> - it serves DNS requests (reporting the list of the most available known peers

Q. Для чего необходима запись NS и почему нельзя обойтись статичным IP?  
A. Запись NS необходима для других нод, на которых запущен twister-seeder. Таким образом, происходит делегирование поддомена вашей ноды другим узлам. Например, если адрес текущей ноды twisterarmyseed.tk, то обращение к nonstd.twisterarmyseed.tk будет возвращать адреса других узлов. 

Это может быть отображено более наглядно с помощью команды `host nonstd.twisterarmyseed.tk`, где twisterarmyseed.tk - адрес хоста и twisterarmydns.tk - адрес NS

Original answer by @miguelfreitas

> Actually it is the NS record that is important. I’m not specialist but my understanding is that you are delegating a subdomain to another server (the one running twister-seeder).
> 
> The A record would just resolve directly to another IP. What we want is to redirect the client to request the answer from that IP. Type ‘host seed.twister.net.co’ to see what i mean.

Q. Какой регистратор домена наиболее оптимален для twister-seeder?  
A. Для данной цели может использоваться любой регистратор, позволяющий добавлять свои NS. 

В качестве бесплатного варианта, могут использоваться провайдеры dot.tk (первый год) или nic.ua (с доменным уровнем pp.ua на постоянной основе).

### Решение проблем

### Ссылки

[Help decentralize twister even more!](http://web.archive.org/web/20150318175101/http://twister.net.co/?p=410)