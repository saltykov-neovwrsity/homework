# Домашнє завдання до 4-го змістовного модуля: Інфраструктура та мережі в DevOps

* **Студент:** Салтиков Андрій Вікторович
* **Дисципліна:** Основи комп'ютерних мереж
* **Модуль:** 4. Інфраструктура та мережі в DevOps
* **Середовище виконання:** Сервер віртуалізації VMware ESXi (Linux VM)

---

## Завдання 1. Аналіз таблиці маршрутизації

### 1.1. Виконана команда та результат

```bash
support@maincopy:~$ ip route
default via 192.168.8.1 dev ens160 proto dhcp src 192.168.8.37 metric 100
172.17.0.0/16 dev docker0 proto kernel scope link src 172.17.0.1 linkdown
172.18.0.0/16 dev br-b48107511831 proto kernel scope link src 172.18.0.1
192.168.8.0/26 dev ens160 proto kernel scope link src 192.168.8.37 metric 100
192.168.8.1 dev ens160 proto dhcp scope link src 192.168.8.37 metric 100
192.168.8.7 dev ens160 proto dhcp scope link src 192.168.8.37 metric 100
192.168.8.8 dev ens160 proto dhcp scope link src 192.168.8.37 metric 100
```

---

### 1.2. Аналіз маршруту за замовчуванням

* **Default route:** `default via 192.168.8.1 dev ens160 proto dhcp src 192.168.8.37 metric 100`
* **Default Gateway (шлюз за замовчуванням):** `192.168.8.1`
* **Мережевий інтерфейс (device):** `ens160`

#### Пояснення запису `default via 192.168.8.1 dev ens160 ...`:

| Компонент запису | Значення | Пояснення |
| :--- | :--- | :--- |
| **`default`** | `0.0.0.0/0` | Маршрут за замовчуванням (*Gateway of Last Resort*). Використовується ядром Linux для всіх IP-пакетів, адреса призначення яких не збігається з жодним більш специфічним локальним маршрутом у таблиці (наприклад, для трафіку в інтернет або інші підмережі). |
| **`via 192.168.8.1`** | Шлюз (`next-hop`) | Вказує IP-адресу маршрутизатора (`192.168.8.1`), якому система передає нелокальні пакети для їхньої подальшої доставки до зовнішніх мереж. |
| **`dev ens160`** | Інтерфейс виходу | Основний мережевий інтерфейс віртуальної машини, через який проходить увесь зовнішній та основний корпоративний трафік. |
| **`proto dhcp src 192.168.8.37 metric 100`** | Метадані маршруту | Маршрут динамічно отримано через DHCP (`proto dhcp`), як адресу відправника за замовчуванням використовується локальний IP хоста (`192.168.8.37`), а `metric 100` задає пріоритет маршруту (менше значення — вищий пріоритет). |

---

## Завдання 2. Дослідження ланцюгів Firewall

### 2.1. Виконана команда та результат

```bash
support@maincopy:~$ sudo iptables -L -n
Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain FORWARD (policy DROP)
target     prot opt source               destination
DOCKER-USER  0    --  0.0.0.0/0            0.0.0.0/0
DOCKER-FORWARD  0    --  0.0.0.0/0            0.0.0.0/0

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination

Chain DOCKER (2 references)
target     prot opt source               destination
ACCEPT     6    --  0.0.0.0/0            172.18.0.4           tcp dpt:5432
ACCEPT     6    --  0.0.0.0/0            172.18.0.3           tcp dpt:8000
ACCEPT     6    --  0.0.0.0/0            172.18.0.2           tcp dpt:6379
DROP       0    --  0.0.0.0/0            0.0.0.0/0
DROP       0    --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER-BRIDGE (1 references)
target     prot opt source               destination
DOCKER     0    --  0.0.0.0/0            0.0.0.0/0
DOCKER     0    --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER-CT (1 references)
target     prot opt source               destination
ACCEPT     0    --  0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED
ACCEPT     0    --  0.0.0.0/0            0.0.0.0/0            ctstate RELATED,ESTABLISHED

Chain DOCKER-FORWARD (1 references)
target     prot opt source               destination
DOCKER-CT  0    --  0.0.0.0/0            0.0.0.0/0
DOCKER-INTERNAL  0    --  0.0.0.0/0            0.0.0.0/0
DOCKER-BRIDGE  0    --  0.0.0.0/0            0.0.0.0/0
ACCEPT     0    --  0.0.0.0/0            0.0.0.0/0
ACCEPT     0    --  0.0.0.0/0            0.0.0.0/0

Chain DOCKER-INTERNAL (1 references)
target     prot opt source               destination

Chain DOCKER-USER (1 references)
target     prot opt source               destination
```

---

### 2.2. Аналіз таблиці `filter`

#### 1. Три основні (вбудовані) ланцюги у таблиці `filter`:

| Ланцюг (Chain) | Default Policy | Призначення |
| :--- | :---: | :--- |
| **`INPUT`** | **`ACCEPT`** | Фільтрує вхідні пакети, призначені безпосередньо для самого хоста (локальних процесів ОС). |
| **`FORWARD`** | **`DROP`** | Фільтрує транзитні пакети, які проходять крізь хост від одного інтерфейсу до іншого (маршрутизація). Політику `DROP` встановлено Docker-демоном для безпечної ізоляції контейнерів за замовчуванням. |
| **`OUTPUT`** | **`ACCEPT`** | Фільтрує вихідні пакети, згенеровані самим локальним хостом. |

*(Додатково у виводі присутні користувацькі ланцюги, створені Docker: `DOCKER`, `DOCKER-USER`, `DOCKER-FORWARD`, `DOCKER-BRIDGE`, `DOCKER-CT`, `DOCKER-INTERNAL`, які викликаються з ланцюга `FORWARD` для контролю доступу до контейнерів).*

#### 2. Default Policy для ланцюга `INPUT`:
* Для ланцюга `INPUT` встановлено політику за замовчуванням **`ACCEPT`** (`Chain INPUT (policy ACCEPT)`). Це означає, що будь-який вхідний пакет, адресований цьому хосту, який не підпав під жодне явне правило відхилення (`DROP`/`REJECT`), буде пропущений.

#### 3. Різниця між ланцюгами `INPUT` та `FORWARD`:
* **`INPUT`** застосовується до трафіку, **кінцевим отримувачем якого є сам локальний сервер** (тобто IP-адреса призначення пакета належить одному з інтерфейсів цього хоста, наприклад SSH-сесія на `192.168.8.37:22`). Такий пакет передається далі вгору по стеку ОС локальному сокету/процесу.
* **`FORWARD`** застосовується до **транзитного (перенаправленого) трафіку**, коли хост виступає в ролі маршрутизатора: пакет приходить на один інтерфейс, але його IP-адреса призначення належить іншому вузлу чи іншій мережі, тому ядро пересилає його через інший інтерфейс без передачі локальним процесам. У нашому середовищі через `FORWARD` проходить трафік між зовнішньою мережею (`ens160`) та віртуальними мережами контейнерів Docker (`docker0`, `br-b48107511831`).

---

## Завдання 3. Мережева ізоляція в Docker

### 3.1. Виконані команди та результат

```bash
support@maincopy:~$ sudo docker run -d --name test-net nginx
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
40748add9f4f: Pull complete
df7e987f4725: Pull complete
0f46490caf80: Pull complete
5dfd90f4cd43: Pull complete
c745cb659b7c: Pull complete
36f6fd318124: Pull complete
b13b36941fe7: Pull complete
Digest: sha256:de707b1306d43065f013aa76e07e2730dc380dd813e45cfd4d36a3cd54fc195d
Status: Downloaded newer image for nginx:latest
3c2682cdf8e690b8086a110b730c506e32745232bd58101b82b9409423a79841

support@maincopy:~$ sudo docker inspect test-net | grep -A 45 '"NetworkSettings"'
        "NetworkSettings": {
            "SandboxID": "ff7cf4dd310c1e06ef3a0ccb1e5cdcd60c602fca51a48ada1be0c0b121e75a9a",
            "SandboxKey": "/var/run/docker/netns/ff7cf4dd310c",
            "Ports": {
                "80/tcp": null
            },
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "DriverOpts": null,
                    "GwPriority": 0,
                    "NetworkID": "79084510953e6719d6ffd0ed0ecbb49605e6331a35c9163f4c93f8cebbdb1ad1",
                    "EndpointID": "0890dcc56897c07625db8cbdcb402f43827a7145c68ae83a93c8230be7c71f82",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                    "MacAddress": "ae:25:5a:a6:66:d0",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "DNSNames": null
                }
            }
        }
    }
]
```

---

### 3.2. Аналіз мережевих параметрів контейнера `test-net`

| Параметр (`NetworkSettings`) | Значення | Пояснення |
| :--- | :--- | :--- |
| **`IPAddress`** | **`172.17.0.2`** (`/16`) | Приватна IPv4-адреса, виділена контейнеру всередині стандартної Docker-підмережі `172.17.0.0/16`. |
| **Docker Network** | **`bridge`** | Стандартна мостова мережа Docker, реалізована на хості через віртуальний комутатор `docker0` (шлюз `172.17.0.1`). |
| **`SandboxKey` (Namespace)** | `/var/run/docker/netns/ff7cf4dd310c` | Окремий ізольований мережевий простір імен Linux (*network namespace*), у якому контейнер має власний мережевий стек, інтерфейс `eth0` та таблицю маршрутизації. |
| **`Ports`** | `"80/tcp": null` | Порт `80` експоновано всередині контейнера, але **не опубліковано** на хості (Port Mapping відсутній). |

#### Чому IP-адреса `172.17.0.2` недоступна напряму з інтернету?

1. **Приватний діапазон адрес (RFC 1918):** адреса `172.17.0.2` належить до приватного блоку `172.16.0.0/12`. Такі адреси призначені лише для внутрішніх мереж і **не маршрутизуються** магістральними маршрутизаторами глобального Інтернету.
2. **Локальна ізоляція за віртуальним мостом (`docker0`) та Network Namespace:** контейнер існує в окремому мережевому просторі імен (`/var/run/docker/netns/ff7cf4dd310c`) і підключений через віртуальну пару інтерфейсів (`veth`) до локального програмного моста `docker0` на хості. Ні інтернет-провайдер, ні корпоративний маршрутизатор `192.168.8.1`, ні сусідні сервери в мережі `192.168.8.0/26` не мають маршрутів до внутрішньої підмережі `172.17.0.0/16` цього хоста.
3. **Відсутність прокидання портів (DNAT) і блокування у Firewall:** оскільки контейнер запущено без прапорця `-p` (`"80/tcp": null`), Docker не створив для нього правил DNAT у таблиці `nat` та дозволяючих правил у ланцюгу `DOCKER` (при тому, що ланцюг `FORWARD` має політику `DROP`). Тому вхідні пакети ззовні не можуть потрапити до контейнера.

---

## Завдання 4. Port Mapping та NAT на практиці

### 4.1. Виконані команди та результат

```bash
support@maincopy:~$ sudo docker run -d -p 8080:80 --name web-server nginx
5e37b067fd620c0fd2cdc225f80810d2e4276e39ef87163a2852d9107726f811

support@maincopy:~$ curl -i localhost:8080
HTTP/1.1 200 OK
Server: nginx/1.31.11
Date: Fri, 18 Dec 2026 12:45:24 GMT
Content-Type: text/html
Content-Length: 896
Last-Modified: Wed, 02 Dec 2026 17:52:24 GMT
Connection: keep-alive
ETag: "6b105ad8-380"
Accept-Ranges: bytes

<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>
<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy,
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>

support@maincopy:~$ sudo iptables -t nat -L -n
Chain PREROUTING (policy ACCEPT)
target     prot opt source               destination
DOCKER     0    --  0.0.0.0/0            0.0.0.0/0            ADDRTYPE match dst-type LOCAL

Chain INPUT (policy ACCEPT)
target     prot opt source               destination

Chain OUTPUT (policy ACCEPT)
target     prot opt source               destination
DOCKER     0    --  0.0.0.0/0           !127.0.0.0/8          ADDRTYPE match dst-type LOCAL

Chain POSTROUTING (policy ACCEPT)
target     prot opt source               destination
MASQUERADE  0    --  172.17.0.0/16        0.0.0.0/0
MASQUERADE  0    --  172.18.0.0/16        0.0.0.0/0

Chain DOCKER (2 references)
target     prot opt source               destination
DNAT       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:6379 to:172.18.0.2:6379
DNAT       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:8000 to:172.18.0.3:8000
DNAT       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:5432 to:172.18.0.4:5432
DNAT       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 to:172.17.0.3:80
```

---

### 4.2. Аналіз роботи Port Mapping та DNAT

* **Результат `curl`:** `HTTP/1.1 200 OK` (вебсервер `nginx/1.31.11` успішно повернув стартову HTML-сторінку *«Welcome to nginx!»*).
* **Результат `iptables` (правило в таблиці `nat`, ланцюг `DOCKER`):**
  ```text
  DNAT       6    --  0.0.0.0/0            0.0.0.0/0            tcp dpt:8080 to:172.17.0.3:80
  ```
  *(Тут `6` — номер протоколу TCP, `dpt:8080` — цільовий порт на хості, `to:172.17.0.3:80` — внутрішня IP-адреса контейнера `web-server` та порт Nginx усередині нього).*

#### Логіка: як Port Mapping дозволяє зовнішньому клієнту дістатися ізольованого контейнера

Прапорець `-p 8080:80` автоматично налаштовує мережевий стек Linux (`netfilter/iptables`) для трансляції портів і адрес між хостом та ізольованим контейнером:

1. **Надходження запиту на хост:** зовнішній клієнт відправляє TCP-пакет на доступну йому IP-адресу хоста (`192.168.8.37:8080`). Клієнту не потрібно знати внутрішню адресу контейнера (`172.17.0.3`).
2. **Перехоплення та підміна адреси призначення (DNAT):** пакет потрапляє в таблицю `nat`, ланцюг `PREROUTING`, де правило `ADDRTYPE match dst-type LOCAL` передає його в ланцюг `DOCKER`. Там спрацьовує знайдене правило **DNAT**: ядро змінює заголовок IP/TCP пакета, замінюючи призначення з `192.168.8.37:8080` на `172.17.0.3:80`. *(Для локальних запитів на `127.0.0.1:8080`, як у випадку `curl localhost:8080`, через виняток `!127.0.0.0/8` у ланцюгу `OUTPUT` трафік додатково приймає процес `docker-proxy` і пересилає в контейнер).*
3. **Маршрутизація та фільтрація (`FORWARD`):** після зміни адреси призначення ядро бачить у таблиці маршрутизації, що `172.17.0.3` належить підмережі `172.17.0.0/16` за інтерфейсом `docker0`. Пакет переходить у ланцюг `FORWARD` таблиці `filter`, де Docker автоматично додав дозволяюче правило `ACCEPT` для `172.17.0.3:80`, і через віртуальний міст `docker0` та пару `veth` доставляється в мережевий namespace контейнера на порт `80`.
4. **Зворотна відповідь (Conntrack / Reverse NAT):** підсистема відстеження станів з'єднань (`conntrack`) запам'ятовує виконану трансляцію. Коли Nginx відповідає з `172.17.0.3:80`, ядро автоматично виконує зворотну підміну адреси джерела назад на `192.168.8.37:8080` і повертає пакет клієнту. Для зовнішнього клієнта це виглядає так, ніби сервіс працює безпосередньо на порту `8080` самого хоста.

---

## Завдання 5. Архітектура Kubernetes: Pod vs Service

### 5.1. Чому контейнери всередині одного Pod можуть спілкуватися через `localhost`?

У Kubernetes мінімальною одиницею розгортання є **Pod**, а не окремий контейнер. Під час створення Pod платформа запускає спеціальний базовий інфраструктурний контейнер (`pause`), який створює **єдиний спільний мережевий простір імен Linux (Shared Network Namespace)** для всього Pod.

Усі прикладні контейнери всередині цього Pod підключаються до цього спільного namespace, а отже поділяють:
* одну спільну IP-адресу Pod;
* спільний петльовий інтерфейс `lo` (`127.0.0.1` / `localhost`);
* спільний простір мережевих портів і таблицю маршрутизації.

Тому процеси в різних контейнерах одного Pod бачать один одного так само, як процеси на одній віртуальній машині: якщо один контейнер (наприклад, вебсервер) слухає порт `8080`, то сусідній контейнер (наприклад, sidecar-проксі або агент збору метрик) може звертатися до нього напряму через `localhost:8080`. При цьому контейнери одного Pod не можуть одночасно займати однаковий номер порту.

---

### 5.2. Навіщо потрібен об'єкт `Service` (`ClusterIP`), якщо у кожного Pod вже є своя IP-адреса?

Пряме звернення до IP-адрес Pod'ів у продакшн-кластері ненадійне з трьох ключових причин, які вирішує `Service (ClusterIP)`:

1. **Ефемерність (тимчасовість) Pod'ів:** Pod'и в Kubernetes є змінними ресурсами. У разі збою контейнера, оновлення версії застосунку (Rolling Update), перепланування на іншу ноду або масштабування старий Pod видаляється, а замість нього створюється новий із **новою динамічною IP-адресою**. Об'єкт `Service` надає **стабільну віртуальну IP-адресу (`ClusterIP`)** та постійне внутрішнє DNS-ім'я (через CoreDNS), які не змінюються при перестворенні Pod'ів.
2. **Абстракція та динамічне виявлення (Service Discovery):** `Service` не прив'язується до конкретних IP, а знаходить потрібні Pod'и динамічно за мітками (**Labels / Selectors**). Клієнтським сервісам достатньо знати лише ім'я сервісу (наприклад, `http://backend-svc:80`).
3. **Балансування навантаження (Load Balancing) та відмовостійкість:** за одним `ClusterIP` зазвичай стоїть кілька реплік Pod'ів. `Service` автоматично розподіляє запити між усіма здоровими (`Ready`) репліками та виключає з ротації Pod'и, які не проходять перевірку готовності (`readinessProbe`).

---

### 5.3. Яку роль відіграє `kube-proxy` у забезпеченні стабільного доступу до сервісів?

**`kube-proxy`** — це системний мережевий агент, який працює на кожній робочій ноді кластера Kubernetes (зазвичай як `DaemonSet`) і перетворює логічну абстракцію `Service` на реальні правила маршрутизації трафіку в ядрі ОС.

Механізм його роботи:
1. **Моніторинг стану кластера:** `kube-proxy` постійно взаємодіє з **Kubernetes API Server**, відстежуючи створення, зміну та видалення об'єктів `Service` і `EndpointSlice` (актуальних списків IP-адрес та портів здорових Pod'ів за кожним сервісом).
2. **Налаштування правил на рівні ядра Linux:** отримавши оновлення, `kube-proxy` синхронізує правила мережевого стека на своїй ноді — у режимі **`iptables`** (ланцюги DNAT із імовірнісним розподілом трафіку), **`IPVS`** (високопродуктивна таблиця L4-балансування в ядрі) або **`nftables`**.
3. **Прозора трансляція трафіку (`ClusterIP -> Pod IP`):** оскільки адреса `ClusterIP` є віртуальною і не прив'язана до жодного фізичного інтерфейсу, коли будь-який Pod на ноді надсилає пакет на `ClusterIP:Port`, правила, створені `kube-proxy`, перехоплюють його ще на виході з інтерфейсу, обирають один із доступних цільових Pod'ів і виконують **DNAT** на його реальну IP-адресу та порт (а на зворотному шляху `conntrack` відновлює адресу `ClusterIP`).

Завдяки цьому навіть при постійних перезапусках або масштабуванні Pod'ів `kube-proxy` за частки секунди оновлює правила на всіх вузлах кластера, гарантуючи клієнтам безперервний і стабільний доступ до сервісів.
