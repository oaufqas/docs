##### IpTables - административный инструмент для настройки правил фильтрации пакетов (файервол в linux). Который управляет netfilter'ом Самое сложное в нем - понять архитектуру

**Netfilter** — это мощный фреймворк (набор инструментов), встроенный в ядро Linux, который обеспечивает фильтрацию сетевого трафика, преобразование сетевых адресов **([[L3#NAT-адресация (Network Address Translation)|NAT]])** и управление пакетами. Он работает как межсетевой экран (фаервол), обрабатывая входящие, исходящие и транзитные пакеты через цепочки правил, часто управляемые утилитой **iptables**.

Как правило, безопасность системы настраивается из идеологии: запрещено все, что не разрешено.

Правила `iptables` слетают после перезагрузки, потому что ==они хранятся только в оперативной памяти (RAM) и применяются "на лету"==.

**Как закрепить правила (сделать их постоянными):**

 **Сохранение правил (Debian/Ubuntu):**  

```bash
sudo apt-get install iptables-persistent -y
sudo systemctl enable netfilter-persistent

# Сохранение изменений
sudo netfilter-persistent save
# или ручной метод:
sudo sh -c "iptables-save > /etc/iptables/rules.v4"

# Загрузить в ядро, при ручном варианте
sudo sh -c "iptables-restore < /etc/iptables/rules.v4"
```

 **Сохранение правил (RHEL/CentOS/Fedora):**  

```bash
sudo dnf install iptables-services -y
sudo systemctl start/enable iptables

service iptables save
# или ручной метод:
iptables-save > /etc/sysconfig/iptables

# Загрузить правила в ядро
sudo iptables-restore < /etc/sysconfig/iptables
```

После этих действий правила будут автоматически загружаться из файлов `/etc/iptables/rules.v4` или `/etc/sysconfig/iptables` при старте системы.

---


![[Pasted image 20260317201851.png]]

**Цепочки (Chains) и Таблицы (Tables)**, нужно представить, что пакет — это посылка, которая проходит через сортировочный центр с несколькими этапами:

##### Таблицы — это разные сортировочные столы:
- `filter` — основной стол (разрешить/заблокировать) (таблица по умолчанию)
- `nat` — стол для подмены адресов
- `mangle` — стол для изменения пакетов
- `raw` — специальные настройки

##### Цепочки — это этапы, которые проходит пакет. Набор правил называется цепочкой, потому что правила читаются сверху вниз до первого совпадения, примеры цепочек:

`INPUT` — пакеты, идущие к твоему серверу (кто-то стучится)
`OUTPUT` — пакеты, идущие от твоего сервера (ты стучишься наружу)
`FORWARD` — пакеты, которые проходят транзитом (сервер как роутер)
`PREROUTING` — самый первый этап входа пакета в систему
`POSTROUTING` — этап отправки пакета после `FORWARD`

![[Pasted image 20260317203232.png]]

##### Политика (Policy) работы цепочки - это действия по умолчанию, если правил для пакета не было найдено, пример смены правил:

```bash
# Полный пример для веб-сервера
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT

iptables -A INPUT -i lo -j ACCEPT
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
iptables -A INPUT -p tcp -m multiport --dports 22,80,443 -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/second -j ACCEPT
iptables -A INPUT -j LOG --log-prefix "IPTABLES-DROP: "
```

#### Синтаксис работы с утилитой iptables выглядит так:

![[Pasted image 20260317123344.png]]


### Основные флаги iptables:

```bash
#### Посмотреть все правила таблицы NAT
iptables -t nat -L -nv
-v   # подробный вывод
-vv  # еще подробнее
-n   # вывод в числах
-t   # таблица, по умолчанию filter
-x   # точные числа, без округления
--line-numbers   # Показывать номера строк
-S   # вывод правил в формате команд


iptables -A INPUT -p tcp --dport 443 -s 95.25.15.0/24 -j ACCEPT
#### Основные флаги действия
-A   # (Append) Добавить правило в конец цепочки
-I   # (Insert) Вставить правило в начало (можно с номером)
-D   # (Delete) Удалить правило (по номеру или тексту)
-R   # (Replace) Заменить правило по номеру
-L   # (List) Показать все правила в цепочке
-F   # (Flush) Удалить все правила из цепочки/таблицы
-Z   # (Zero) Обнулить счётчики пакетов/байт
-N   # (New chain) Создать новую пользовательскую цепочку
-X   # (Delete chain) Удалить пустую пользовательскую цепочку
-P   # (Policy) Установить политику по умолчанию для цепочки
-E   # (Rename chain) Переименовать пользовательскую цепочку


#### Базовые условия
-s   # (source) ip подключающегося устройства
-p   # Протокол (tcp, icmp)
-d   # (destination) ip устройства назначения
-i   # Входящий интерфейс (lo, eth0)
-o   # Исходящий интерфейс (wlan0)
-f   # Фрагментированные пакеты

--sport   # Source port (порт источника)
--dport   # Destination port (порт назначения)
--tcp-flags   # Проверка TCP-флагов
--syn         # SYN-пакеты (сокращение от --tcp-flags SYN,RST,ACK SYN)
--icmp-type   # Тип ICMP


#### Модули (-m)
-m state      # Проверка состояния соединения -m state --state NEW,ESTABLISHED
-m conntrack  # Современная проверка состояния -m conntrack --ctstate NEW
-m multiport  # Несколько портов -m multiport --dports 80,443,8080
-m limit      # Ограничение частоты -m limit --limit 10/minute
-m recent     # Список недавних соединений (для защиты) -m recent --set
-m mac        # MAC-адрес источника -m mac --mac-source 00:11:22:33:44:55
-m time       # Ограничение по времени -m time --timestart 09:00 --timestop 18:00
-m comment    # Комментарий к правилу -m comment --comment "Разрешить SSH"
-m iprange    # Диапазон IP-адресов -m iprange --src-range ip.a-192.168.1.200
-m length     # Длина пакета -m length --length 0:500
-m ttl        # TTL пакета -m ttl --ttl-gt 64


#### Цели (-j)
ACCEPT # Разрешить пакет
DROP # Просто удаление пакета, никаких признаков работы сервера с нашей стороны.
REJECT # Это ICMP ответ запрещенным подключениям, например о том, что подключение запрещено. Явное обозначение работы файервола.
LOG # Записать в лог (не прерывает обработку)
RETURN # Выйти из пользовательской цепочки
DNAT # Изменить адрес назначения (в nat таблице)
SNAT # Изменить адрес источника (в nat таблице)
MASQUERADE # Динамический SNAT для PPPoE/DHCP
REDIRECT # Перенаправить на локальный порт
MARK # Поставить метку на пакет
```

Если стучаться на закрытый файерволом сервер целью `REJECT`, ответы будут отличаться в зависимости от используемого протокола:

- **TCP (порт 443):** Фаервол обычно настроен отправлять в ответ TCP-пакет с флагом **RST** (Reset) и ACK (`--reject-with tcp-reset`). Для вашей программы или браузера это выглядит точно так же, как если бы сервер был доступен, но на 443 порту просто не запущен никакой веб-сервер (ошибка _Connection refused_).

- **UDP (порт 53):** У протокола UDP нет понятия «установки соединения» и флага RST. Поэтому фаервол отправляет сообщение по совершенно другому протоколу — **ICMP**, обычно с кодом **Destination Unreachable: Port Unreachable** (Type 3, Code 3).

### Частоиспользуемые команды iptables:


```bash
# Политики по умолчанию (что делать, если нет правила)
iptables -P INPUT DROP    # По умолчанию блокировать входящие
iptables -P OUTPUT ACCEPT # Разрешать исходящие
iptables -A INPUT -i lo -j ACCEPT # Разрешить loopback

# Разрешить SSH (чтобы не заблокировать себя)
iptables -A INPUT -p tcp --dport 22 -j ACCEPT

# Ограничить число подключений (защита от брутфорса)
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --set
iptables -A INPUT -p tcp --dport 22 -m state --state NEW -m recent --update --seconds 60 --hitcount 4 -j DROP

# Разрешить только свой офисный IP на порт 443
iptables -A INPUT -p tcp --dport 443 -s 95.25.15.0/24 -j ACCEPT
iptables -A INPUT -p tcp -m multiport --dport 80, 443, 8080 -j DROP

# Разрешить уже установленные соединения
iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT

# Установить в начало правило, запрещающее определенному ip вход
iptables -I INPUT -s 209.175.153.23 -j DROP


#### NAT


# Маскарадинг (выход в интернет с локальных IP)
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# Проброс порта 8080 снаружи на внутренний сервер 192.168.1.10:80
iptables -t nat -A PREROUTING -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:80

# Проброс с учётом обратного трафика
iptables -A FORWARD -p tcp -d 192.168.1.10 --dport 80 -j ACCEPT


#### Лимитирование


# Ограничить ICMP ping
iptables -A INPUT -p icmp --icmp-type echo-request -m limit --limit 1/second -j ACCEPT
iptables -A INPUT -p icmp --icmp-type echo-request -j DROP

# Ограничить новые соединения на порт 80
iptables -A INPUT -p tcp --dport 80 -m conntrack --ctstate NEW -m limit --limit 50/minute -j ACCEPT


#### Удаление правил


# Удалить по номеру (сначала посмотреть с --line-numbers)
iptables -L INPUT --line-numbers
iptables -D INPUT 5

# Удалить конкретное правило (скопировать из iptables -S)
iptables -D INPUT -p tcp -m tcp --dport 22 -j ACCEPT

# Очистить всё (осторожно!)
iptables -F
iptables -t nat -F
iptables -t mangle -F
iptables -X

```


---

# Разбор цепочек из Docker и Kubernetes

## Таблица filter (фильтрация пакетов)


 ###### Chain INPUT (пакеты, идущие к самому хосту)

|Правило|Объяснение|
|---|---|
|`KUBE-PROXY-FIREWALL`|Защита для load balancer сервисов. Проверяет новые соединения (ctstate NEW)|
|`KUBE-NODEPORTS`|Обработка NodePort сервисов (порты 30000-32767). Также health check сервисов|
|`KUBE-EXTERNAL-SERVICES`|Маршрутизация трафика к сервисам с ExternalIP или LoadBalancer|
|`KUBE-FIREWALL`|Блокирует локальные соединения (из 127.0.0.0/8) к сервисам, которые не должны их получать|

###### Chain FORWARD (транзитные пакеты через хост)

|Правило|Объяснение|
|---|---|
|`KUBE-PROXY-FIREWALL`|Та же защита, что и в INPUT|
|`KUBE-FORWARD`|**Главная цепочка K8s для форварда**|
|`KUBE-SERVICES`|Маршрутизация к сервисам (для случаев, когда хост проксирует трафик)|
|`KUBE-EXTERNAL-SERVICES`|Внешние сервисы|
|`CNI-FORWARD`|**Правила CNI плагина** (обычно Calico или Flannel)|
|`DOCKER-USER`|Пользовательские правила Docker|
|`DOCKER-FORWARD`|Docker forwarding|

###### **Chain KUBE-FORWARD** (разбор)

|Правило|Объяснение|
|---|---|
|`DROP ... ctstate INVALID`|Отбрасывает пакеты с невалидным состоянием (защита от атак)|
|`ACCEPT ... mark match 0x4000/0x4000`|Пропускает пакеты, помеченные K8s (маркер 0x4000 = "это наш трафик")|
|`ACCEPT ... ctstate RELATED,ESTABLISHED`|Пропускает уже установленные соединения|

###### **Chain CNI-FORWARD** (разбор)

|Правило|Объяснение|
|---|---|
|`CNI-ADMIN`|Административные правила CNI|
|`ACCEPT ... 10.244.0.193 ctstate RELATED,ESTABLISHED`|Пропускает уже установленные соединения к конкретному поду (IP 10.244.0.193)|
|`ACCEPT ... 10.244.0.193`|Пропускает трафик **от** этого пода|

**Что такое 10.244.0.193?** Это IP-адрес пода в сети CNI (обычно Flannel использует сеть 10.244.0.0/16). Каждое правило — отдельный под в кластере.

# Таблица nat (трансляция адресов)

Это самая важная таблица для Kubernetes. Именно здесь происходит магия ClusterIP и NodePort.

###### Chain PREROUTING (до маршрутизации)

|Правило|Объяснение|
|---|---|
|`KUBE-SERVICES`|**Самое важное правило!** Перехватывает трафик, идущий к ClusterIP сервисов, и перенаправляет на KUBE-SVC-* цепочки|
|`DOCKER_OUTPUT`|Docker: перенаправляет запросы к host.minikube.internal|
|`DOCKER`|Docker: обрабатывает локальные адреса (ADDRTYPE match dst-type LOCAL)|

###### Chain OUTPUT (исходящие пакеты)

|Правило|Объяснение|
|---|---|
|`KUBE-SERVICES`|Перехватывает исходящие запросы к ClusterIP (например, под обращается к другому сервису)|
|`DOCKER_OUTPUT`|Docker|
|`DOCKER`|Docker для не-loopback адресов|

###### Chain POSTROUTING (после маршрутизации)

|Правило|Объяснение|
|---|---|
|`KUBE-POSTROUTING`|Маскарадинг (SNAT) для трафика, идущего от подов наружу|
|`MASQUERADE 172.17.0.0/16`|Docker bridge network (классический docker0)|
|`CNI-*`|**Отдельная цепочка для каждого пода!** Занимается маскарадингом трафика от конкретного пода|

---

#### Расшифровка цепочек KUBE-SVC и KUBE-SEP

Это сердце service mesh в iptables.

 - **KUBE-SVC-xxx** (Service) - Представляет собой **ClusterIP сервис**. Содержит правила балансировки нагрузки на поды.
-  **KUBE-SEP-xxx** (Service EndPoint) - Представляет собой **конкретный под (endpoint)** сервиса.

### Пример из вывода (сервис `dp-svc:nginx`):

**KUBE-SVC-2GQI7DNT3UQ2XTIE** (сервис с IP 10.110.57.108 на порту 80)

|Правило|Объяснение|
|---|---|
|`KUBE-MARK-MASQ ... !10.244.0.0/16`|Если источник не из сети подов — поставить маркер 0x4000 (нужно будет SNAT)|
|`KUBE-SEP-7QKYKHQKF53F45PL`|33.3% трафика → под 10.244.0.198:80|
|`KUBE-SEP-LODTPWVG4RLZLCI5`|50% от оставшегося → под 10.244.0.200:80|
|`KUBE-SEP-3WQO5N3RO4JMIQMJ`|Оставшийся трафик → под 10.244.0.208:80|

**Как работает probability:**

- Первое правило: `probability 0.333...` → 1/3 трафика
- Второе правило: `probability 0.500...` → 1/2 от оставшихся 2/3 = еще 1/3
- Третье правило: остаток → еще 1/3


**KUBE-SEP-7QKYKHQKF53F45PL** (эндпоинт для пода 10.244.0.198)

|Правило|Объяснение|
|---|---|
|`KUBE-MARK-MASQ`|Поставить маркер на пакет (для последующего SNAT)|
|`DNAT ... to:10.244.0.198:80`|**Заменить IP назначения** с ClusterIP на реальный IP пода|

---

# Docker цепочки (кратко)

|Цепочка|Назначение|
|---|---|
|`DOCKER`|Правила для контейнеров, работающих в host network|
|`DOCKER-FORWARD`|Форвардинг между контейнерами|
|`DOCKER-USER`|Пользовательские правила (применяются до DOCKER-FORWARD)|
|`DOCKER-CT`|Отслеживание состояния (conntrack) для Docker|
|`DOCKER-BRIDGE`|Связывает правила Docker bridge сети|

**DOCKER_OUTPUT** и **DOCKER_POSTROUTING** в таблице nat обеспечивают работу встроенного DNS в Docker (`127.0.0.11`).

---

## CNI цепочки (почему их так много?)

Каждый под в кластере получает **собственную цепочку** в таблице nat:

```text
CNI-45a2f215a61e11e663ccff6d
CNI-9954ba9520cfb62ca64fc2df
CNI-fb537de73100a606a7ba34fd
```


**Зачем?** CNI плагин (Flannel в Minikube) создает отдельную цепочку для каждого пода, чтобы:

1. Применять маскарадинг (SNAT) для исходящего трафика пода
2. Управлять политиками сети (network policies)
3. Обеспечивать изоляцию между подами


__Что внутри CNI-_ цепочки?_*

|Правило|Объяснение|
|---|---|
|`ACCEPT ... 10.244.0.0/16`|Пропускать трафик внутри сети подов (не маскарадить)|
|`MASQUERADE ... !base-address.mcast.net/4`|Маскарадить трафик во внешние сети (не в мультикаст)|

---

## Маркер 0x4000 (KUBE-MARK-MASQ)

Это **ключевая концепция** Kubernetes в iptables:

|Где встречается|Значение|
|---|---|
|`KUBE-MARK-MASQ`|Ставит маркер 0x4000 на пакет|
|`KUBE-POSTROUTING`|Если маркер есть → делаем SNAT|
|`KUBE-FORWARD`|Если маркер есть → пропускаем пакет|
|`KUBE-SVC-*`|Ставит маркер на пакеты, пришедшие НЕ из сети подов|

**Логика:**

1. Пакет приходит извне (не из 10.244.0.0/16) → K8S ставит маркер 0x4000
2. При прохождении через FORWARD пакет с маркером пропускается
3. При выходе пакет с маркером маскарадится (SNAT)