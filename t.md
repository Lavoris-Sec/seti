## Часть 1. Выполнение Лабораторной работы №6: DHCP, DHCP Relay и DHCP Snooping

В этой работе мы переводим сеть с ручного (статического) назначения IP-адресов на динамическое распределение с помощью централизованного **DHCP-сервера**. Межсетевое взаимодействие для DHCP-запросов обеспечивает **DHCP Relay** на L3-коммутаторах, а защиту от сетевых атак — **DHCP Snooping** на L2-коммутаторах доступа.

---

### Шаг 1. Настройка DHCP-сервера (`Server0`)

`Server0` находится в VLAN 6 (`server`) со статическим IP-адресом `10.14.6.254/24` и шлюзом `10.14.6.2`.

На `Server0` (вкладка **Services** $\rightarrow$ **DHCP**) включаем службу (**Service: On**) и создаем 4 пула для пользовательских и административных VLAN:

| Название пула (Pool Name) | Gateway | DNS Server | Start IP Address | Subnet Mask | Max Users |
| --- | --- | --- | --- | --- | --- |
| **buhgalter_pool** (VLAN 2) | `10.14.2.2` | `10.14.6.254` | `10.14.2.10` | `255.255.255.0` | `50` |
| **qa_pool** (VLAN 3) | `10.14.3.2` | `10.14.6.254` | `10.14.3.10` | `255.255.255.0` | `50` |
| **dev_pool** (VLAN 4) | `10.14.4.2` | `10.14.6.254` | `10.14.4.10` | `255.255.255.0` | `50` |
| **management_pool** (VLAN 5) | `10.14.5.2` | `10.14.6.254` | `10.14.5.10` | `255.255.255.0` | `50` |

---

### Шаг 2. Настройка DHCP Relay на L3-коммутаторах (`SW_L3_1` и `SW_L3_2`)

Поскольку DHCP-запросы от клиентов отправляются в виде широковещательных пакетов (`255.255.255.255`), они не пропадают за пределы своего VLAN. Для перенаправления этих запросов на `Server0` (`10.14.6.254`) на SVI-интерфейсах L3-коммутаторов перенастраиваем агент ретрансляции `ip helper-address`.

#### Конфигурация `SW_L3_1`:

```text
enable
configure terminal

interface vlan 2
 ip helper-address 10.14.6.254
exit

interface vlan 3
 ip helper-address 10.14.6.254
exit

interface vlan 4
 ip helper-address 10.14.6.254
exit

interface vlan 5
 ip helper-address 10.14.6.254
exit

```

#### Конфигурация `SW_L3_2` (резервный шлюз):

```text
enable
configure terminal

interface vlan 2
 ip helper-address 10.14.6.254
exit

interface vlan 3
 ip helper-address 10.14.6.254
exit

interface vlan 4
 ip helper-address 10.14.6.254
exit

interface vlan 5
 ip helper-address 10.14.6.254
exit

```

---

### Шаг 3. Настройка DHCP Snooping на L2-коммутаторах доступа (`SW_L2_1`, `SW_L2_2`, `SW_L2_3`)

Функция **DHCP Snooping** блокирует вредоносные (недоверенные) DHCP-серверы и защищает сеть от исчерпания адресов.

На всех L2-коммутаторах (`SW_L2_1`, `SW_L2_2`, `SW_L2_3`):

1. Включаем DHCP Snooping глобально и для используемых VLAN.
2. Отключаем вставку Option 82 (команда `no ip dhcp snooping information option`), чтобы Packet Tracer и Cisco IOS не сбрасывали пакеты с недоверенных портов без надобности.
3. Назначаем **доверенными (Trust)** магистральные аплинки `Gig0/1` и `Gig0/2`, ведущие к L3-коммутаторам.
4. На пользовательских портах `Fa0/1` и `Fa0/2` ограничиваем скорость DHCP-запросов (Rate Limit = 10 пак/сек) для защиты от DHCP Starvation.
5. Включаем сверку MAC-адресов кадра и DHCP-запроса.

#### Команды для `SW_L2_1`:

```text
enable
configure terminal

ip dhcp snooping
ip dhcp snooping vlan 2,3,4,5
no ip dhcp snooping information option
ip dhcp snooping verify mac-address

! Доверенные порты (к L3 коммутаторам / DHCP серверу)
interface range Gig0/1 - 2
 ip dhcp snooping trust
exit

! Недоверенные пользовательские порты
interface range Fa0/1 - 2
 ip dhcp snooping limit rate 10
exit

```

#### Команды для `SW_L2_2`:

```text
enable
configure terminal

ip dhcp snooping
ip dhcp snooping vlan 2,3,4,5
no ip dhcp snooping information option
ip dhcp snooping verify mac-address

interface range Gig0/1 - 2
 ip dhcp snooping trust
exit

interface range Fa0/1 - 2
 ip dhcp snooping limit rate 10
exit

```

#### Команды для `SW_L2_3`:

```text
enable
configure terminal

ip dhcp snooping
ip dhcp snooping vlan 2,3,4,5
no ip dhcp snooping information option
ip dhcp snooping verify mac-address

interface range Gig0/1 - 2
 ip dhcp snooping trust
exit

interface range Fa0/1 - 2
 ip dhcp snooping limit rate 10
exit

```

---

### Шаг 4. Перевод рабочих станций на DHCP

На всех клиентских компьютерах (**PC0** – **PC6**) заходим в настройки сетевой карты (**Desktop** $\rightarrow$ **IP Configuration**) и переключаем режим с **Static** на **DHCP**.

* **Результат:** Каждое устройство успешно получает IP-адрес из соответствующего пула, правильно установленный шлюз по умолчанию (`10.14.X.2`) и адрес DNS-сервера (`10.14.6.254`).

---

## Часть 2. Полный теоретический курс (L2/L3, VLAN, VTP, Port Security, STP/RPVST, DHCP, DHCP Relay, DHCP Snooping)

---

### 1. Фундаментальные основы адресации и канального взаимодействия

#### 1.1. Канальный (L2) vs Сетевой (L3) уровень OSI

* **Канальный уровень (L2 — Data Link):**
* Единица передачи — **Кадр (Frame)**.
* Адресация — физический **MAC-адрес** (48 бит / 6 байт), `00:0D:97:76:B7:43`.
* Зона действия — строго внутри одного широковещательного домена (одной локальной подсети / VLAN).
* Устройства обработки — L2-коммутаторы, использующие таблицу коммутации `MAC-address-table`.


* **Сетевой уровень (L3 — Network):**
* Единица передачи — **Пакет (Packet)**.
* Адресация — логический **IP-адрес** (32 бита / 4 байта для IPv4), `10.14.2.10`.
* Зона действия — межсетевое взаимодействие по всей глобальной/корпоративной сети.
* Устройства обработки — Маршрутизаторы (Routers) и L3-коммутаторы, использующие таблицу маршрутизации `IP routing table`.



#### 1.2. Маска подсети и механизм принятия решения хостом

Маска подсети (`255.255.255.0` или `/24`) разделяет IP-адрес на **номер сети** и **номер хоста**.
Перед отправкой данных ПК производит поразрядную логическую операцию **`И` (AND)** между своим IP и своей маской, а также между целевым IP и своей маской:

1. **Intra-Subnet (внутри своей подсети):** Если адреса сетей совпали, ПК запускает **ARP-запрос** (*«Чей IP X.X.X.X?»*) и отправляет кадр **напрямую на MAC-адрес целевого ПК**.
2. **Inter-Subnet (в чужую подсеть):** Если адреса сетей не совпали, ПК не ищет MAC-адрес получателя. Он ищет через ARP MAC-адрес своего **Default Gateway (шлюза по умолчанию)** и отправляет кадр ему.

---

### 2. Виртуальные сети и магистральные каналы

* **VLAN (Virtual Local Area Network):** Логическое разделение коммутатора на изолированные широковещательные домены. Кадры из VLAN 2 не попадают в VLAN 3 на L2-уровне без участия L3-маршрутизатора.
* **Access-порт:** Порт доступа, принадлежащий одному VLAN. Передает нетегированный (Untagged) трафик клиентских устройств.
* **Trunk-порт:** Магистральный порт, передающий трафик множества VLAN между коммутаторами.
* **Стандарт IEEE 802.1Q:** Внедряет в заголовок Ethernet II **4-байтовый тег**, содержащий **VLAN ID** (12 бит, от 1 до 4094).
* **VTP (VLAN Trunking Protocol):** Протокол Cisco для централизованного распространения базы VLAN.
* **Server:** Создает/удаляет VLAN, рассылает обновления.
* **Client:** Принимает обновления, редактировать VLAN не может.
* **Transparent:** Игнорирует VTP, пробрасывает кадры далее, позволяет создавать локальные VLAN.


* **SVI (Switch Virtual Interface):** Виртуальный L3-интерфейс на коммутаторе (`interface Vlan X`), выступающий шлюзом по умолчанию для устройств подсети.

---

### 3. Безопасность на L2-уровне (Port Security)

Механизм **Port Security** проверяет входящие кадры по полю `Source MAC`:

* **Режимы нарушения (Violation Modes):**
1. **Protect:** Отбрасывает кадры с чужих MAC, порт работает, счетчик нарушений не растет.
2. **Restrict:** Отбрасывает кадры с чужих MAC, порт работает, счетчик нарушений увеличивается, генерируется Syslog.
3. **Shutdown (по умолчанию):** При обнаружении неавторизованного MAC порт моментально выключается и переходит в статус **`err-disable`**.


* **Sticky MAC:** Автоматически заносит первые изученные MAC-адреса в энергонезависимый файл конфигурации (`running-config`).

---

### 4. Протоколы связующего дерева (STP и RPVST+)

#### 4.1. Проблема петель L2 и назначение STP

Ethernet-кадры **не имеют поля TTL (Time to Live)**. При наличии физических колец широковещательные кадры (ARP) начинают циркулировать бесконечно, вызывая **широковещательный шторм (Broadcast Storm)** и забивая 100% ресурсов сети.
**STP (IEEE 802.1D)** логически блокирует дублирующие каналы, создавая древовидную топологию без петель.

#### 4.2. Структура Bridge ID и кадров BPDU

Коммутаторы обмениваются каждые 2 секунды служебными кадрами **BPDU (Bridge Protocol Data Unit)**.


$$\text{Bridge ID} = \text{Priority (2 байта)} + \text{MAC-адрес (6 байт)}$$


В PVST+/RPVST+ к базовому приоритету добавляется номер VLAN (**System ID Extension**):


$$\text{Priority} = \text{Base Priority (кратно 4096)} + \text{VLAN ID}$$

#### 4.3. Выборы в STP

1. **Root Bridge (Корневой коммутатор):** Коммутатор с наименьшим Bridge ID.
2. **Root Port (RP):** Порт не-корневого коммутатора с минимальной стоимостью пути (`Root Path Cost`) к Root Bridge.
3. **Designated Port (DP):** Назначенный рабочий порт в конкретном физическом сегменте.
4. **Alternate / Blocking Port:** Заблокированный резервный порт.

#### 4.4. Сравнение версий STP

| Протокол | Стандарт IEEE | Кол-во деревьев | Состояния портов | Время сходимости |
| --- | --- | --- | --- | --- |
| **CST** | 802.1D | 1 на всю сеть | Blocking, Listening, Learning, Forwarding, Disabled | 30–50 секунд |
| **PVST+** | Cisco | 1 на каждый VLAN | Blocking, Listening, Learning, Forwarding, Disabled | 30–50 секунд |
| **RSTP** | 802.1w | 1 на всю сеть | Discarding, Learning, Forwarding | $< 1$ секунды |
| **Rapid PVST+** | Cisco | 1 на каждый VLAN | Discarding, Learning, Forwarding | $< 1$ секунды |

* **Portfast:** Переводит клиентские Access-порты в состояние `Forwarding` мгновенно.
* **BPDU Guard:** Отключает Portfast-порт в `err-disable` при обнаружении стороннего BPDU-кадра.

---

### 5. Протокол DHCP, DHCP Relay и DHCP Snooping

#### 5.1. Принцип работы DHCP (Процесс DORA)

Динамическое получение IP-адреса проходит в 4 этапа:

1. **Discover (Обнаружение):** Клиент отправляет широковещательный запрос `DHCPDISCOVER` (`SRC IP: 0.0.0.0`, `DST IP: 255.255.255.255`, `UDP Port 67/68`).
2. **Offer (Предложение):** DHCP-сервер предлагает клиенту свободный IP-адрес в пакете `DHCPOFFER`.
3. **Request (Запрос):** Клиент подтверждает выбор адреса пакетом `DHCPREQUEST`.
4. **Acknowledge (Подтверждение):** Сервер фиксирует аренду и отправляет маску, шлюз и DNS в пакете `DHCPACK`.

#### 5.2. DHCP Relay (`ip helper-address`)

Широковещательный запрос `255.255.255.255` блокируется на границе VLAN/L3-маршрутизатора.
Команда **`ip helper-address <IP_Server>`** перехватывает широковещательный UDP-запрос клиентов (порты 67/68), превращает его в одноадресный (**Unicast**) пакет и пересылает напрямую на центральный DHCP-сервер через другие подсети.

#### 5.3. Защита от атак через DHCP Snooping

**DHCP Snooping** — функция L2-безопасности, анализирующая и фильтрующая DHCP-трафик.

* **Доверенные порты (Trusted):** Порты, за которыми находятся легитимные DHCP-серверы (Trunk-аплинки). Пропускают все DHCP-пакеты.
* **Недоверенные порты (Untrusted):** Пользовательские порты. **Блокируют** входящие служебные ответы `DHCPOFFER` и `DHCPACK`.
* **Предотвращаемые атаки:**
1. **Rogue DHCP Server (Поддельный сервер):** Злоумышленник пытается раздавать клиентам поддельные IP/DNS/шлюзы. Блокируется на недоверенном порту.
2. **DHCP Starvation (Исчерпание пула):** Атакующий генерирует тысячи запросов с поддельными MAC. Блокируется командой `ip dhcp snooping limit rate`.


* **DHCP Snooping Binding Table:** Таблица связок `MAC + IP + Lease Time + VLAN + Port`, создаваемая коммутатором для последующего использования в стандартах DAI (Dynamic ARP Inspection) и IP Source Guard.

---

## Часть 3. Единый технический паспорт комплексной сети (Лабораторные работы №1–6)

### 1. Сводная таблица IP-адресации и параметров DHCP ($N = 14$)

| Устройство | Привязка к VLAN | Способ получения IP | IP-адрес / Маска | Default Gateway | DNS Server |
| --- | --- | --- | --- | --- | --- |
| **PC0** | VLAN 2 (`buhgalter`) | **DHCP** | `10.14.2.10 /24` | `10.14.2.2` | `10.14.6.254` |
| **PC1** | VLAN 3 (`qa`) | **DHCP** | `10.14.3.10 /24` | `10.14.3.2` | `10.14.6.254` |
| **PC2** | VLAN 4 (`dev`) | **DHCP** | `10.14.4.10 /24` | `10.14.4.2` | `10.14.6.254` |
| **PC3** | VLAN 4 (`dev`) | **DHCP** | `10.14.4.11 /24` | `10.14.4.2` | `10.14.6.254` |
| **PC4** | VLAN 3 (`qa`) | **DHCP** | `10.14.3.11 /24` | `10.14.3.2` | `10.14.6.254` |
| **PC5** | VLAN 2 (`buhgalter`) | **DHCP** | `10.14.2.11 /24` | `10.14.2.2` | `10.14.6.254` |
| **PC6** | VLAN 5 (`managment`) | **DHCP** | `10.14.5.10 /24` | `10.14.5.2` | `10.14.6.254` |
| **Server0** | VLAN 6 (`server`) | **Static** | `10.14.6.254 /24` | `10.14.6.2` | `127.0.0.1` |
| **SW_L3_1** | SVI Vlan 2–6 | **Static (SVI)** | `10.14.X.2 /24` | — | — |
| **SW_L3_2** | SVI Vlan 2–6 | **Static (SVI)** | `10.14.X.3 /24` | — | — |

---

### 2. Единая таблица портов и защитных механизмов коммутаторов

| Коммутатор | Порт | Режим | VLAN | Port Security | Rapid PVST Role / Cost | DHCP Snooping Status |
| --- | --- | --- | --- | --- | --- | --- |
| **SW_L3_1** | `Gig1/0/1` | Trunk | 2–6 | — | Root Primary (vlan 2,3,4,6) | Relay Agent (`10.14.6.254`) |
|  | `Gig1/0/2` | Trunk | 2–6 | — | — | Relay Agent (`10.14.6.254`) |
|  | `Gig1/0/3` | Access | VLAN 6 | — | Portfast, BPDU Guard | Trusted Interface |
|  | `Gig1/0/24` | Trunk | 2–6 | — | Inter-Switch Link | Trusted Interface |
| **SW_L3_2** | `Gig1/0/1` | Trunk | 2–6 | — | Root Primary (vlan 5) | Relay Agent (`10.14.6.254`) |
|  | `Gig1/0/23` | Access | VLAN 5 | — | Portfast, BPDU Guard | Untrusted Interface |
|  | `Gig1/0/24` | Trunk | 2–6 | — | Inter-Switch Link | Trusted Interface |
| **SW_L2_1** | `Fa0/1` | Access | VLAN 2 | Max 2, Protect | Portfast, BPDU Guard | Untrusted (Limit 10 pps) |
|  | `Fa0/2` | Access | VLAN 3 | Max 2, Protect | Portfast, BPDU Guard | Untrusted (Limit 10 pps) |
|  | `Gig0/1` | Trunk | 2–6 | — | VLAN 3 Cost 80000 | **Trusted** |
|  | `Gig0/2` | Trunk | 2–6 | — | VLAN 2 Cost 80000 | **Trusted** |
| **SW_L2_2** | `Fa0/1` | Access | VLAN 4 | — | Portfast, BPDU Guard | Untrusted (Limit 10 pps) |
|  | `Fa0/2` | Access | VLAN 4 | — | Portfast, BPDU Guard | Untrusted (Limit 10 pps) |
|  | `Gig0/1` | Trunk | 2–6 | — | Default Cost | **Trusted** |
|  | `Gig0/2` | Trunk | 2–6 | — | Default Cost | **Trusted** |
| **SW_L2_3** | `Fa0/1` | Access | VLAN 2 | — | Portfast, BPDU Guard | Untrusted (Limit 10 pps) |
|  | `Fa0/2` | Access | VLAN 3 | — | Portfast, BPDU Guard | Untrusted (Limit 10 pps) |
|  | `Gig0/1` | Trunk | 2–6 | — | VLAN 3 Cost 80000 | **Trusted** |
|  | `Gig0/2` | Trunk | 2–6 | — | VLAN 2 Cost 80000 | **Trusted** |

---

### 3. Команды верификации работы сети

#### Проверка DHCP Snooping на L2-коммутаторах:

```text
SW_L2_1# show ip dhcp snooping
SW_L2_1# show ip dhcp snooping binding

```

* **Ожидаемый результат:** Коммутатор выводит список всех доверенных/недоверенных интерфейсов и актуальную таблицу связок (`MAC-адрес`, `IP-адрес`, `VLAN`, `Порт`).

#### Проверка RPVST+:

```text
SW_L3_1# show spanning-tree summary
SW_L2_1# show spanning-tree vlan 2

```

#### Проверка таблицы маршрутизации L3:

```text
SW_L3_1# show ip route

```
