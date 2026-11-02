# Технический паспорт учебной сети

Вариант 14 · Сеть kalenkov.loc · Сохранённый проект lab6.pkt · Проверка 2 ноября 2026 года · Ревизия 2 после изменения DHCP и маршрутизации

Паспорт описывает состав, соединения и фактические настройки сети и служит личным справочником при работе в Cisco Packet Tracer. Настроены VLAN и VTP, маршрутизация на SW_L3_1 и SW_L3_2, Rapid PVST+, Port Security и DHCP Snooping на трёх L2-коммутаторах, DHCP-сервер и relay. EtherChannel и HSRP пока отсутствуют. Есть расхождения с первоначальным описанием и несколько настроек, требующих проверки или исправления.

Основной источник фактов — сохранённый lab6.pkt размером 97 312 байт. Его конфигурация прочитана локально; исходный файл не изменялся. Открытая сессия Packet Tracer может содержать несохранённые изменения. Факты ниже относятся к файлу, а не к предполагаемому состоянию сети после загрузки и сходимости протоколов.

Статус «настроено» означает наличие параметров в сохранённом проекте. Сохранённая DHCP-аренда подтверждает запись сервера, но не гарантирует текущий адрес ПК после перезапуска. Проверки ping, времени сходимости и атак в этой ревизии не выполнялись. Номера лабораторных не назначены произвольно: разделы названы по присланным методичкам.

## 1 Состав сети и имена устройств

| Имя в схеме | Hostname IOS | Модель | Назначение |
| --- | --- | --- | --- |
| Multilayer Switch2 | SW_L3_1 | 3650-24PS | Основной L3; шлюзы .2; VTP server |
| Multilayer Switch1 | SW_L3_2 | 3650-24PS | L3-маршрутизация; SVI .3; VTP client; HSRP пока нет |
| Switch1 | SW_L2_1 | 2960-24TT | PC0 и PC1 |
| Switch2 | SW_L2_2 | 2960-24TT | PC2 и PC3 |
| Switch3 | SW_L2_3 | 2960-24TT | PC5 и PC4 |
| Router0 | Router | 2911 | Подключён, но не настроен для передачи трафика |
| Server0 | — | Server-PT | DHCP-сервер |
| PC0–PC5 | — | PC-PT | Шесть DHCP-клиентов |
| PC6 | — | PC-PT | ПК управления с DHCP |
| Power Distribution Device0 | — | Power Distribution Device | Вспомогательное устройство питания |

Всего 15 объектов устройств: 5 коммутаторов, 1 маршрутизатор, 1 сервер, 7 ПК и 1 устройство питания. В сетевой части 16 медных соединений. IOS L2-коммутаторов — 15.0, L3 — 16.3.2, Router0 — 15.1.

Удобный ориентир: Multilayer Switch2 в графическом поле — это SW_L3_1, а Multilayer Switch1 — SW_L3_2. Номер в подписи значка не совпадает с номером hostname.

## 2 VLAN и план адресации

| VLAN | Имя в файле | Подсеть | Диапазон хостов | Broadcast | Шлюз |
| --- | --- | --- | --- | --- | --- |
| 2 | buhgalter | 10.14.2.0/24 | 10.14.2.1–254 | 10.14.2.255 | 10.14.2.2 |
| 3 | qa | 10.14.3.0/24 | 10.14.3.1–254 | 10.14.3.255 | 10.14.3.2 |
| 4 | dev | 10.14.4.0/24 | 10.14.4.1–254 | 10.14.4.255 | 10.14.4.2 |
| 5 | managment | 10.14.5.0/24 | 10.14.5.1–254 | 10.14.5.255 | 10.14.5.2 |
| 6 | server | 10.14.6.0/24 | 10.14.6.1–254 | 10.14.6.255 | 10.14.6.2 |

VLAN 1 — default, SVI Vlan1 на коммутаторах выключен и не имеет IP. В базе также присутствуют стандартные VLAN 1002–1005. Написание managment сохранено как в проекте. VLAN 3 и 4 называются qa и dev; в методичке они названы hr и workers. Имена отделов адаптированы, номера VLAN сохранены.

Каждая из пяти проектных /24-подсетей содержит 254 допустимых адреса хостов. Маска интерфейса Server0 исправлена на 255.255.255.0 и согласована с VLAN 6. Все SVI и рабочие DHCP-пулы также используют /24.

| Устройство | SVI или интерфейс | IP и маска | Шлюз |
| --- | --- | --- | --- |
| SW_L3_1 | Vlan2–Vlan6 | 10.14.X.2 /24, X = 2…6 | Маршрутизация подключённых сетей |
| SW_L3_2 | Vlan2–Vlan6 | 10.14.X.3 /24, X = 2…6 | Маршрутизация включена; автоматического резервирования шлюза нет |
| SW_L2_1 | Vlan5 | 10.14.5.4 /24 | 10.14.5.2 |
| SW_L2_2 | Vlan5 | 10.14.5.5 /24 | 10.14.5.2 |
| SW_L2_3 | Vlan5 | 10.14.5.6 /24 | 10.14.5.2 |
| PC6 | FastEthernet0 | 10.14.5.11 /24, DHCP-аренда | 10.14.5.2 |
| Server0 | FastEthernet0 | 10.14.6.254 /24, static | 10.14.6.2 |

## 3 Полная таблица физических соединений

| Сторона A | Порт A | Сторона B | Порт B | Кабель |
| --- | --- | --- | --- | --- |
| SW_L3_2 | Gi1/0/23 | PC6 | Fa0 | Прямой |
| PC0 | Fa0 | SW_L2_1 | Fa0/1 | Прямой |
| SW_L2_2 | Fa0/1 | PC2 | Fa0 | Прямой |
| SW_L2_2 | Fa0/2 | PC3 | Fa0 | Прямой |
| PC5 | Fa0 | SW_L2_3 | Fa0/1 | Прямой |
| SW_L2_1 | Fa0/2 | PC1 | Fa0 | Прямой |
| PC4 | Fa0 | SW_L2_3 | Fa0/2 | Прямой |
| SW_L3_2 | Gi1/0/1 | SW_L2_3 | Gi0/1 | Перекрёстный |
| SW_L3_1 | Gi1/0/3 | Server0 | Fa0 | Прямой |
| SW_L3_1 | Gi1/0/1 | SW_L2_1 | Gi0/1 | Перекрёстный |
| SW_L3_1 | Gi1/0/2 | SW_L2_2 | Gi0/1 | Перекрёстный |
| Router0 | Gi0/0 | SW_L3_1 | Gi1/0/4 | Прямой |
| SW_L3_1 | Gi1/0/24 | SW_L3_2 | Gi1/0/24 | Перекрёстный |
| SW_L2_3 | Gi0/2 | SW_L3_1 | Gi1/0/21 | Перекрёстный |
| SW_L2_1 | Gi0/2 | SW_L3_2 | Gi1/0/2 | Перекрёстный |
| SW_L2_2 | Gi0/2 | SW_L3_2 | Gi1/0/3 | Перекрёстный |

Дополнительные резервные соединения, пропущенные в старом паспорте: SW_L3_1 Gi1/0/21 ↔ SW_L2_3 Gi0/2; SW_L3_2 Gi1/0/2 ↔ SW_L2_1 Gi0/2; SW_L3_2 Gi1/0/3 ↔ SW_L2_2 Gi0/2.

| Коммутатор | Явно задан trunk | Подключённые порты без явного mode trunk |
| --- | --- | --- |
| SW_L3_1 | Gi1/0/1, Gi1/0/2, Gi1/0/24 | Gi1/0/21; Gi1/0/4 к Router0 также без специальной настройки |
| SW_L3_2 | Gi1/0/1, Gi1/0/24 | Gi1/0/2, Gi1/0/3 |
| Все три L2 | Gi0/1, Gi0/2 | Нет среди межкоммутаторных подключений |

На трёх резервных портах L3 нельзя записывать «настроен switchport mode trunk»: команды нет. Для Catalyst 3650 режим по умолчанию — dynamic auto, поэтому при trunk на другом конце возможно согласование через DTP. Рабочий режим надо смотреть через show interfaces trunk и show interfaces … switchport. По одному отсутствию команды нельзя объявлять эти линии неработающими.

Ни на одном коммутаторе нет ограничения switchport trunk allowed vlan 2-6. Поэтому «VLAN 2–6» — перечень используемых пользовательских VLAN, а не настроенный allowed list. Native VLAN явно не менялся.

[Cisco — режимы trunk и значения по умолчанию для Catalyst 3650](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3650/software/release/16-3/configuration_guide/b_163_consolidated_3650_cg/b_163_consolidated_3650_cg_chapter_010001110.html)

## 4 Конечные устройства и DHCP аренды

| ПК | MAC | Режим | Аренда сервера или static IP | Шлюз | DNS |
| --- | --- | --- | --- | --- | --- |
| PC0 | 0060.7083.C2C1 | DHCP | 10.14.2.10 | 10.14.2.2 | 10.14.6.254 |
| PC1 | 0060.4729.0996 | DHCP | 10.14.3.11 | 10.14.3.2 | 10.14.6.254 |
| PC2 | 0030.F2D8.B4BC | DHCP | 10.14.4.12 | 10.14.4.2 | 10.14.6.254 |
| PC3 | 000A.F307.62DE | DHCP | 10.14.4.10 | 10.14.4.2 | 10.14.6.254 |
| PC4 | 0030.A30D.756E | DHCP | 10.14.3.12 | 10.14.3.2 | 10.14.6.254 |
| PC5 | 0030.F26B.9B66 | DHCP | 10.14.2.11 | 10.14.2.2 | 10.14.6.254 |
| PC6 | 0001.C79B.C358 | DHCP | 10.14.5.11 | 10.14.5.2 | 10.14.6.254 |

Для PC0–PC6 поля текущего IP и маски интерфейса в сохранённом XML пусты. Таблица выше использует сопоставление MAC с DHCP-арендами Server0; маска рабочих пулов — /24. После повторной выдачи аренды изменились также у части PC0–PC5; в таблице приведены записи текущего сохранения, а не закреплённые адреса.

PC6 переведён на DHCP. В management_pool сохранена аренда 10.14.5.11 для MAC 0001.C79B.C358; шлюз 10.14.5.2, DNS 10.14.6.254. Прежний статический адрес 10.14.5.100 больше не используется в настройке интерфейса. Это осознанное изменение относительно статического адреса администратора из VLAN-методички.

Server0: MAC 0001.C96A.D3EB; IP 10.14.6.254; маска 255.255.255.0; шлюз 10.14.6.2; собственный DNS-клиент не настроен. Маска /8 из предыдущей ревизии исправлена. Свежие тесты межвлановой связности в этой проверке не выполнялись.

## 5 VTP и межвлановая маршрутизация

| Параметр | Сохранённое значение |
| --- | --- |
| VTP domain | kalenkov.loc |
| VTP version | 1 |
| VTP server | SW_L3_1 |
| VTP clients | SW_L3_2, SW_L2_1, SW_L2_2, SW_L2_3 |
| Текущая ревизия базы | 80 на всех пяти коммутаторах |
| VTP password | Не задан |
| Пользовательские VLAN | 2, 3, 4, 5, 6 на всех пяти коммутаторах |

На обоих L3-коммутаторах присутствует ip routing. SW_L3_1 имеет SVI 10.14.2.2–10.14.6.2 /24 и остаётся шлюзом, указанным клиентам. SW_L3_2 имеет SVI 10.14.2.3–10.14.6.3 /24; маршрутизация включена, и конфигурация сохранена в startup-config. Автоматическое принятие адреса шлюза .2 при отказе SW_L3_1 пока не настроено: для этого нужен отдельный механизм резервирования.

На обоих L3-коммутаторах на Vlan2, Vlan3, Vlan4 и Vlan5 прописан ip helper-address 10.14.6.254. На Vlan6 helper отсутствует. После включения ip routing на SW_L3_2 настройка relay присутствует на двух маршрутизирующих устройствах; самостоятельный тест каждого пути relay не выполнялся.

Маршрутов по умолчанию и статических маршрутов в running-config L3 нет. HSRP/VRRP/GLBP не настроены. При отказе SW_L3_1 резервные кабели STP не заменяют клиентам адрес шлюза .2. Router0 имеет shutdown и no ip address на Gi0/0, Gi0/1 и Gi0/2. Его связь с SW_L3_1 — физически проложенный, но не введённый в работу канал; выхода в Интернет в проекте не настроено.

## 6 Rapid PVST и защита клиентских портов

На всех пяти коммутаторах включён spanning-tree mode rapid-pvst. Таблица показывает заданные базовые приоритеты, без добавления VLAN ID. Операционные роли root и состояния портов после сходимости отдельно не снимались.

| VLAN | SW_L3_1 | SW_L3_2 | Предпочитаемый root по настройке |
| --- | --- | --- | --- |
| 2 | 4096 | 8192 | SW_L3_1 |
| 3 | 4096 | 8192 | SW_L3_1 |
| 4 | 4096 | 8192 | SW_L3_1 |
| 5 | 8192 | 4096 | SW_L3_2 |
| 6 | 4096 | 8192 | SW_L3_1 |

| Коммутатор | Порт | Настройка стоимости | Физический сосед |
| --- | --- | --- | --- |
| SW_L2_1 | Gi0/1 | VLAN 3 cost 80000 | SW_L3_1 |
| SW_L2_1 | Gi0/2 | VLAN 2 cost 80000 | SW_L3_2 |
| SW_L2_3 | Gi0/1 | VLAN 3 cost 80000 | SW_L3_2 |
| SW_L2_3 | Gi0/2 | VLAN 2 cost 80000 | SW_L3_1 |
| SW_L2_2 | Gi0/1 и Gi0/2 | Явных cost нет | Оба L3 |

Одинаковые номера uplink-портов на SW_L2_1 и SW_L2_3 ведут к разным L3. Поэтому фраза «VLAN 2 через Gi0/1 к SW_L3_1, VLAN 3 через Gi0/2 к SW_L3_2» не подходит сразу к обоим коммутаторам. У SW_L2_3 Gi0/1 ведёт к SW_L3_2. Это важно при объяснении путей трафика; окончательный путь определяется результатом STP, а не одной строкой cost.

PortFast и BPDU Guard включены на Fa0/1 и Fa0/2 всех трёх L2, на SW_L3_1 Gi1/0/3 к серверу и на SW_L3_2 Gi1/0/23 к PC6. На межкоммутаторных портах эти команды не заданы. Измерения «перестроение менее 1 секунды» в паспорте не заявляются.

## 7 Port Security и DHCP Snooping

| Порты | Access VLAN | Port Security | PortFast и BPDU Guard | DHCP Snooping |
| --- | --- | --- | --- | --- |
| SW_L2_1 Fa0/1; Fa0/2 | 2; 3 | Включён, max 2, protect | Включены | Untrusted, limit rate 10 |
| SW_L2_2 Fa0/1; Fa0/2 | 4; 4 | Включён, max 2, protect | Включены | Untrusted, limit rate 10 |
| SW_L2_3 Fa0/1; Fa0/2 | 2; 3 | Включён, max 2, protect | Включены | Untrusted, limit rate 10 |
| Все L2 Gi0/1; Gi0/2 | Trunk | Не задан | Не заданы | Trust |
| SW_L3_1 Gi1/0/3 | 6 | Не задан | Включены | Snooping на L3 не включён |
| SW_L3_2 Gi1/0/23 | 5 | Не задан | Включены | Нет snooping limit rate 10 |

Port Security настроен на шести клиентских портах трёх L2, а не только SW_L2_1. Статические secure MAC и sticky-команды отсутствуют. Ограничивается число изучаемых MAC; режим protect отбрасывает трафик нарушающего адреса после достижения лимита. Это не равнозначно строгой привязке ПК к одному заранее известному MAC и не доказывает блокировку любого MAC-spoofing.

```text
ip dhcp snooping vlan 2-5
no ip dhcp snooping information option
ip dhcp snooping
! На Gi0/1 и Gi0/2 каждого L2
ip dhcp snooping trust
! На Fa0/1 и Fa0/2 каждого L2
ip dhcp snooping limit rate 10
```

Этот набор присутствует на SW_L2_1, SW_L2_2 и SW_L2_3. На L3 snooping и trust-команд нет: пометки DHCP Snooping Trust у серверного порта и межъядерного соединения в старом паспорте были лишними. Защита применяется на уровне доступа L2; PC6 подключён непосредственно к L3 и не имеет такого же ограничения.

Строка ip dhcp snooping verify mac-address в running-config не отображается. Это не доказательство выключенной проверки: на Catalyst она может быть включена по умолчанию. Точный статус Packet Tracer следует проверить через show ip dhcp snooping. Проверка сопоставляет source MAC Ethernet и client hardware address DHCP; это не универсальная проверка подлинности клиента.

[Cisco — значения DHCP Snooping по умолчанию на Catalyst 2960-X](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960x/software/15-2_7_e/configuration_guide/b_1527e_consolidated_2960x_cg/m_sec_dhcp_cg.html)

В файлах flash L2-коммутаторов сохранены записи snooping-binding. Это дополнительное подтверждение ранее сформированных привязок, а не актуальный вывод оперативной таблицы после нового запуска:

### SW_L2_1 сохранённые привязки

```text
10.14.2.10 2 0060.7083.C2C1 0 FastEthernet0/1                            ba18ea4e
10.14.3.11 3 0060.4729.0996 0 FastEthernet0/2                            c2dbe043
```

### SW_L2_2 сохранённые привязки

```text
10.14.4.10 4 000A.F307.62DE 0 FastEthernet0/2                            5c6eceec
10.14.4.12 4 0030.F2D8.B4BC 0 FastEthernet0/1                            a0963b48
```

### SW_L2_3 сохранённые привязки

```text
10.14.2.11 2 0030.F26B.9B66 0 FastEthernet0/1                            89db358c
10.14.3.12 3 0030.A30D.756E 0 FastEthernet0/2                            131caa11
```

## 8 DHCP пулы и службы Server0

DHCP включён на FastEthernet0 Server0. Есть четыре рабочих пула и стандартный serverPool. Срок аренды в сохранённых параметрах — 86 400 000 мс, то есть 24 часа; reservations отсутствуют.

| Пул | Сеть и маска | Диапазон | Максимум | Шлюз | DNS |
| --- | --- | --- | --- | --- | --- |
| buhgalter_pool | 10.14.2.0 /24 | 10.14.2.10–10.14.2.59 | 50 | 10.14.2.2 | 10.14.6.254 |
| qa_pool | 10.14.3.0 /24 | 10.14.3.10–10.14.3.59 | 50 | 10.14.3.2 | 10.14.6.254 |
| dev_pool | 10.14.4.0 /24 | 10.14.4.10–10.14.4.59 | 50 | 10.14.4.2 | 10.14.6.254 |
| management_pool | 10.14.5.0 /24 | 10.14.5.10–10.14.5.59 | 50 | 10.14.5.2 | 10.14.6.254 |
| serverPool | 10.14.6.0 /24 | 10.14.6.0–10.14.6.254 | 255 | 0.0.0.0 | 0.0.0.0 |

serverPool теперь относится к 10.14.6.0/24, START_IP = 10.14.6.0, END_IP = 10.14.6.254, MAX_USERS = 255. Сохранённых аренд этого пула нет. Диапазон некорректен: включает адрес сети .0 и статически занятые .2 (SW_L3_1), .3 (SW_L3_2), .254 (Server0). Шлюз и DNS пула — 0.0.0.0. Следует определить, нужен ли DHCP в серверной VLAN, и ограничить диапазон свободными адресами. Текущая конфигурация не является безопасным пулом для VLAN 6; автоматическое изменение интерфейсных параметров сервера не гарантирует корректность стандартного пула.

В DHCP выдаётся DNS 10.14.6.254, однако DNS_SERVER/ENABLED на Server0 равен 0, база записей пуста. Поэтому настроена выдача адреса DNS, но не работающий DNS-сервис. Пинг по IP и разрешение имён — разные проверки.

Пулы VLAN 2–4 начинаются с .10 и захватывают часть резерва .4–.20 из VLAN-методички. В текущем файле это действительные параметры; при строгом следовании исходному IP-плану диапазоны следует согласовать, например начиная с .21. Это предложение для следующей ревизии, а не уже внесённое изменение.

## 9 Выполненные действия по каждой лабораторной

### IP адресация и деление сети на подсети

- В проекте использован вариант N = 14 и пять подсетей 10.14.2.0/24–10.14.6.0/24.
- Назначены адреса шлюзов .2, второго L3 .3 и управления L2 .4/.5/.6 в VLAN 5.
- PC6 переведён со статического 10.14.5.100 на DHCP; сохранённая аренда — 10.14.5.11/24.
- Server0 использует статический 10.14.6.254/24; маска исправлена и совпадает с проектным планом.

Отдельные расчётные упражнения методички в .pkt не представлены. Вариант 14 её задания VLSM использует 146.77.0.0/16 и группы на 550, 116, 200, 256 и 170 узлов. Это отдельное задание, не адресный план данного проекта. Не следует описывать эти расчёты как восстановленные из lab6.pkt; пользователь сообщает, что ранние лабораторные выполнены.

### Коммутация ARP консоль и безопасность L2

- Собрана сеть доступа: три L2, два L3 и конечные устройства.
- Коммутаторам назначены hostname SW_L2_1–3 и SW_L3_1–2.
- На Fa0/1–2 всех трёх L2 настроены access VLAN, Port Security, максимум два MAC, violation protect.
- На клиентских портах L2 добавлены description; на SW_L2_3 тексты двух описаний перепутаны относительно фактических подключений.

Просмотр ARP/CAM, отправка учебных конвертов и эксперименты со сменой MAC являются действиями лабораторной. Конечная конфигурация не доказывает, что каждый эксперимент был выполнен. Строгая привязка secure MAC из демонстрационного примера не сохранена; самостоятельное задание допускает выбор violation.

### VLAN VTP и Inter VLAN Routing

- Созданы и распространены VLAN 2–6; настроен домен kalenkov.loc, один VTP server и четыре client.
- Клиенты распределены по access VLAN: PC0/PC5 — 2, PC1/PC4 — 3, PC2/PC3 — 4, PC6 — 5, Server0 — 6.
- Настроены SVI VLAN 2–6 на обоих L3, Vlan5 и default-gateway на L2.
- Включён ip routing на SW_L3_1 и SW_L3_2; у SW_L3_2 также подтверждён startup-config.
- Trunk явно задан на всех L2 uplink и на пяти межкоммутаторных портах L3 суммарно.

Отличия: на трёх резервных L3-портах нет явного trunk; описания uplink-портов отсутствуют; названия отделов адаптированы; DHCP-диапазоны частично занимают резерв. Межвлановый ping в этой проверке не выполнен.

### STP и Rapid PVST

- Добавлены резервные соединения каждого L2 с обоими L3 и канал между L3.
- На пяти коммутаторах включён rapid-pvst.
- Заданы приоритеты: SW_L3_1 предпочтительный root VLAN 2/3/4/6, SW_L3_2 — VLAN 5.
- На SW_L2_1 и SW_L2_3 настроены VLAN-specific cost 80000.
- На всех подключённых клиентских портах и серверном порту включены PortFast и BPDU Guard.

Подтверждены параметры, а не время переключения и текущие root/alternate-порты. Для сверки со стрелками индивидуального задания нужно сопоставлять реальные соседние устройства: у SW_L2_3 направление портов отличается от SW_L2_1.

### DHCP DHCP Relay и DHCP Snooping

- Включён DHCP Server0 и созданы четыре рабочих пула с 50 адресами каждый.
- PC0–PC6 переведены на DHCP; сервер хранит семь соответствующих аренд.
- На SVI VLAN 2–5 обоих L3 записан helper 10.14.6.254.
- На всех трёх L2 включён snooping VLAN 2–5, отключена вставка Option 82.
- На uplink L2 включён trust, на клиентских Fa0/1–2 установлен limit rate 10.

PC6 теперь использует DHCP. DHCP-серверы на маршрутизаторе и коммутаторах, показанные в учебных примерах, в итоговой сети не настроены. Эксперимент с Rogue DHCP и проверка starvation не подтверждены текущим файлом. Маска Server0 исправлена; остаются проблемы стандартного serverPool и выключенного DNS. Работа всех путей и защитных механизмов требует отдельных тестов.

### Агрегирование каналов

В текущем проекте не выполнено: отсутствуют channel-group и interface Port-channel; ETHERCHANNEL_MANAGER не содержит каналов. Между двумя L3 проложен один кабель, поэтому резервные uplink к разным коммутаторам не являются EtherChannel. Методичка предусматривает отдельные упражнения LACP и PAgP и агрегированный канал в основной VLAN-схеме. Они не добавляются в список выполненного.

### FHRP и HSRP

В текущем проекте не выполнено: standby-команд и виртуальных шлюзов нет. Клиенты используют физические адреса SVI .2. Методичка задаёт VIP 10.14.X.1 для VLAN 2–6 и требует обновить шлюзы DHCP-пулов. Для VLAN 2/4/6 указан active SW_L3_1, для VLAN 5 — SW_L3_2. В строке VLAN 3 написано SW_L2_2, хотя задание требует HSRP на паре L3; это вероятная опечатка, которую следует уточнить, а не переносить в конфигурацию.

При будущем переходе на HSRP нужно также учесть статические шлюзы Server0 и L2-коммутаторов, а PC6 должен получить новый шлюз из обновлённого DHCP-пула. Сейчас эти изменения не внесены.

## 10 Расхождения и приоритет проверки

| Приоритет | Факт в сохранённой сети | Что учесть |
| --- | --- | --- |
| Высокий | HSRP нет; ip routing включён на обоих L3 | Автоматического резервирования адреса шлюза пока нет |
| Средний | DNS-служба выключена, DHCP выдаёт её адрес | Если нужны имена — настроить DNS и записи, затем проверить |
| Высокий | serverPool 10.14.6.0–254 /24 включает адрес сети и занятые статические адреса | Определить назначение и ограничить пул свободными адресами |
| Средний | Три резервных L3-порта без mode trunk | Проверить согласованный режим; при необходимости задать явно |
| Средний | DHCP .10–.59 пересекает резерв .4–.20 | Согласовать с исходным IP-планом |
| Низкий | Description SW_L2_3 Fa0/1 и Fa0/2 перепутаны | Fa0/1 → PC5 buhgalter; Fa0/2 → PC4 qa |
| Выполнено | PC6 DHCP; аренда 10.14.5.11 /24 | Обновлено в паспорте |
| Выполнено | Server0 10.14.6.254 /24 | Маска согласована с VLAN 6 |
| Выполнено | SW_L3_2 ip routing в running-config и startup-config | Маршрутизация включена и сохранена |
| Учёт | Port Security на всех трёх L2 | Исправлено в этом паспорте |
| Учёт | Trust и rate limit на L3 отсутствуют | Не приписывать им защиту, которой нет |
| Проверка | STARTUPCONFIG заполнен только у SW_L3_2; у остальных пяти IOS-устройств пуст | Для остальных проверить show startup-config и сохранение в NVRAM |
| Проверка | Нет свежей матрицы ping и замера сходимости | Не утверждать 100% связность или менее 1 секунды |

Наличие running-config внутри .pkt и сохранение в NVRAM — разные вещи. В новой ревизии SW_L3_2 имеет startup-config, совпадающий с running-config. У SW_L3_1, SW_L2_1–3 и Router0 STARTUPCONFIG по-прежнему пуст. Для них следует проверить сохранение конфигурации перед перезагрузкой. В ходе подготовки паспорта команды изменения сети не выполнялись.

## 11 Команды для быстрой проверки в Cisco

Ниже команды просмотра, а не журнал выполненных тестов. Поддержка отдельных вариантов синтаксиса зависит от устройства Packet Tracer.

| Где | Команды | Что проверить |
| --- | --- | --- |
| Каждый коммутатор | show running-config; show startup-config | Фактические и сохранённые настройки |
| Каждый коммутатор | show vlan brief; show vtp status | VLAN, домен, режим и ревизия |
| Каждый коммутатор | show interfaces trunk | Рабочие trunk и allowed/forwarding VLAN |
| Резервные L3-порты | show interfaces gigabitEthernet1/0/21 switchport (SW_L3_1); аналогично 1/0/2 и 1/0/3 на SW_L3_2 | Административный и операционный режим |
| Оба L3 | show ip interface brief; show ip route | SVI up/up и маршрутизация |
| Все коммутаторы | show spanning-tree vlan 2; show spanning-tree vlan 3; show spanning-tree vlan 5 | Root, роли, cost и состояния |
| Все L2 | show port-security interface fastEthernet0/1; аналогично Fa0/2 | Лимит, secure MAC, violations |
| Все L2 | show ip dhcp snooping; show ip dhcp snooping binding | VLAN, trust, rate и MAC verification |
| PC0–PC6 | ipconfig /all | Текущий адрес, маска, шлюз, DNS |
| После будущих лаб | show etherchannel summary; show standby brief | Проверка EtherChannel и HSRP после настройки |

Минимальная проверка связности: PC0↔PC5, PC1↔PC4, PC2↔PC3 внутри VLAN; затем между VLAN и к 10.14.6.254. Отдельно проверить PC6, получение новых DHCP-аренд, DNS по имени при включённой службе и восстановление при отключении одного uplink. Потерю первых пакетов из-за ARP нужно отделять от устойчивого отказа. Испытания с отключением линий и тестовыми атакующими устройствами выполнять в копии проекта.

## 12 Исходные материалы и границы ревизии

Паспорт объединяет сохранённую конфигурацию сети и сопоставление с семью предоставленными методичками. Исходное текстовое описание использовано как список утверждений для проверки; при расхождении приоритет отдан lab6.pkt. Тексты заданий не считались доказательством их выполнения.

- ip_адресация_деление_сети_на_подсети.docx
- switching arp console l2 security.docx
- лабораторная работа VLAN  4.0.docx
- Лабораторая работа STP.docx
- Изучение_протокола_DHCP_dhcp_relay_dhcp_snooping_mrk.docx
- Лабораторная_работа_агрегиирование_каналов_2_0.docx
- FHRP Лаба.docx

Расчётные задания, демонстрационные схемы и эксперименты из методичек не объявлены выполненными без следов в итоговой сети. Если они делались в отдельных .pkt, это отдельные материалы, которые можно добавить к следующей ревизии паспорта.

SHA-256 проверенного lab6.pkt: e86a8b9ab7c0527fc07b3349f06aab4dbd82c9699cd08c274d62fbcfb34ac7dc

[Локальное чтение формата PKT — исходный код конвертера](https://github.com/jeamxn/cisco-pka-to-xml)

## Изменения в ревизии 2

- Проверен новый сохранённый lab6.pkt от 2 ноября 2026 года, размер 97 312 байт.
- Подтверждены маска Server0 /24, DHCP PC6 и ip routing на SW_L3_2.
- У SW_L3_2 подтверждено сохранение running-config в startup-config.
- Обновлены все семь DHCP-аренд, сохранённые snooping-привязки, ревизия VTP (80) и приложение конфигураций.
- Зафиксировано изменение serverPool на диапазон 10.14.6.0–10.14.6.254; его некорректный диапазон остаётся открытым вопросом.
- EtherChannel и HSRP по-прежнему отсутствуют. DNS-служба выключена. Новые ping и испытания отказов не выполнялись.

## 13 Приложение с конфигурациями устройств

Ниже полный текст RUNNINGCONFIG каждого IOS-устройства из сохранённого проекта. VLAN database и VTP учитываются отдельно в разделах выше: не все параметры Packet Tracer представлены в running-config. Это снимок существующей сети, не готовый сценарий для исправления ошибок.

### SW_L3_1

```text
!
version 16.3.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SW_L3_1
!
!
no profinet
!
!
!
!
!
!
no ip cef
ip routing
!
no ipv6 cef
!
!
!
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode rapid-pvst
spanning-tree vlan 2-4,6 priority 4096
spanning-tree vlan 5 priority 8192
!
!
!
!
!
!
interface GigabitEthernet1/0/1
 switchport mode trunk
!
interface GigabitEthernet1/0/2
 switchport mode trunk
!
interface GigabitEthernet1/0/3
 switchport access vlan 6
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface GigabitEthernet1/0/4
!
interface GigabitEthernet1/0/5
!
interface GigabitEthernet1/0/6
!
interface GigabitEthernet1/0/7
!
interface GigabitEthernet1/0/8
!
interface GigabitEthernet1/0/9
!
interface GigabitEthernet1/0/10
!
interface GigabitEthernet1/0/11
!
interface GigabitEthernet1/0/12
!
interface GigabitEthernet1/0/13
!
interface GigabitEthernet1/0/14
!
interface GigabitEthernet1/0/15
!
interface GigabitEthernet1/0/16
!
interface GigabitEthernet1/0/17
!
interface GigabitEthernet1/0/18
!
interface GigabitEthernet1/0/19
!
interface GigabitEthernet1/0/20
!
interface GigabitEthernet1/0/21
!
interface GigabitEthernet1/0/22
!
interface GigabitEthernet1/0/23
!
interface GigabitEthernet1/0/24
 switchport mode trunk
!
interface GigabitEthernet1/1/1
!
interface GigabitEthernet1/1/2
!
interface GigabitEthernet1/1/3
!
interface GigabitEthernet1/1/4
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan2
 mac-address 0010.11e9.2701
 ip address 10.14.2.2 255.255.255.0
 ip helper-address 10.14.6.254
!
interface Vlan3
 mac-address 0010.11e9.2702
 ip address 10.14.3.2 255.255.255.0
 ip helper-address 10.14.6.254
!
interface Vlan4
 mac-address 0010.11e9.2703
 ip address 10.14.4.2 255.255.255.0
 ip helper-address 10.14.6.254
!
interface Vlan5
 mac-address 0010.11e9.2704
 ip address 10.14.5.2 255.255.255.0
 ip helper-address 10.14.6.254
!
interface Vlan6
 mac-address 0010.11e9.2705
 ip address 10.14.6.2 255.255.255.0
!
ip classless
!
ip flow-export version 9
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
!
end
```

### SW_L3_2

```text
!
version 16.3.2
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SW_L3_2
!
!
no profinet
!
!
!
!
!
!
no ip cef
ip routing
!
no ipv6 cef
!
!
!
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode rapid-pvst
spanning-tree vlan 5 priority 4096
spanning-tree vlan 2-4,6 priority 8192
!
!
!
!
!
!
interface GigabitEthernet1/0/1
 switchport mode trunk
!
interface GigabitEthernet1/0/2
!
interface GigabitEthernet1/0/3
!
interface GigabitEthernet1/0/4
!
interface GigabitEthernet1/0/5
!
interface GigabitEthernet1/0/6
!
interface GigabitEthernet1/0/7
!
interface GigabitEthernet1/0/8
!
interface GigabitEthernet1/0/9
!
interface GigabitEthernet1/0/10
!
interface GigabitEthernet1/0/11
!
interface GigabitEthernet1/0/12
!
interface GigabitEthernet1/0/13
!
interface GigabitEthernet1/0/14
!
interface GigabitEthernet1/0/15
!
interface GigabitEthernet1/0/16
!
interface GigabitEthernet1/0/17
!
interface GigabitEthernet1/0/18
!
interface GigabitEthernet1/0/19
!
interface GigabitEthernet1/0/20
!
interface GigabitEthernet1/0/21
!
interface GigabitEthernet1/0/22
!
interface GigabitEthernet1/0/23
 switchport access vlan 5
 switchport mode access
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface GigabitEthernet1/0/24
 switchport mode trunk
!
interface GigabitEthernet1/1/1
!
interface GigabitEthernet1/1/2
!
interface GigabitEthernet1/1/3
!
interface GigabitEthernet1/1/4
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan2
 mac-address 0002.17c4.b801
 ip address 10.14.2.3 255.255.255.0
 ip helper-address 10.14.6.254
!
interface Vlan3
 mac-address 0002.17c4.b802
 ip address 10.14.3.3 255.255.255.0
 ip helper-address 10.14.6.254
!
interface Vlan4
 mac-address 0002.17c4.b803
 ip address 10.14.4.3 255.255.255.0
 ip helper-address 10.14.6.254
!
interface Vlan5
 mac-address 0002.17c4.b804
 ip address 10.14.5.3 255.255.255.0
 ip helper-address 10.14.6.254
!
interface Vlan6
 mac-address 0002.17c4.b805
 ip address 10.14.6.3 255.255.255.0
!
ip classless
!
ip flow-export version 9
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
!
end
```

### SW_L2_1

```text
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SW_L2_1
!
!
!
!
!
ip dhcp snooping vlan 2-5
no ip dhcp snooping information option
ip dhcp snooping
!
spanning-tree mode rapid-pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 description Connected to PC0(buhgalter)
 switchport access vlan 2
 ip dhcp snooping limit rate 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect 
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/2
 description Connected to PC1 (qa)
 switchport access vlan 3
 ip dhcp snooping limit rate 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect 
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
 ip dhcp snooping trust
 switchport mode trunk
 spanning-tree vlan 3 cost 80000
!
interface GigabitEthernet0/2
 ip dhcp snooping trust
 switchport mode trunk
 spanning-tree vlan 2 cost 80000
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan5
 ip address 10.14.5.4 255.255.255.0
!
ip default-gateway 10.14.5.2
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

### SW_L2_2

```text
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SW_L2_2
!
!
!
!
!
ip dhcp snooping vlan 2-5
no ip dhcp snooping information option
ip dhcp snooping
!
spanning-tree mode rapid-pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 description Connected to PC2 (dev)
 switchport access vlan 4
 ip dhcp snooping limit rate 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect 
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/2
 description Connected to PC3 (dev)
 switchport access vlan 4
 ip dhcp snooping limit rate 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect 
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
 ip dhcp snooping trust
 switchport mode trunk
!
interface GigabitEthernet0/2
 ip dhcp snooping trust
 switchport mode trunk
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan5
 ip address 10.14.5.5 255.255.255.0
!
ip default-gateway 10.14.5.2
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

### SW_L2_3

```text
!
version 15.0
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname SW_L2_3
!
!
!
!
!
ip dhcp snooping vlan 2-5
no ip dhcp snooping information option
ip dhcp snooping
!
spanning-tree mode rapid-pvst
spanning-tree extend system-id
!
interface FastEthernet0/1
 description Connected to PC4 (qa)
 switchport access vlan 2
 ip dhcp snooping limit rate 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect 
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/2
 description Connected to PC5 (buhgalter)
 switchport access vlan 3
 ip dhcp snooping limit rate 10
 switchport mode access
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect 
 spanning-tree portfast
 spanning-tree bpduguard enable
!
interface FastEthernet0/3
!
interface FastEthernet0/4
!
interface FastEthernet0/5
!
interface FastEthernet0/6
!
interface FastEthernet0/7
!
interface FastEthernet0/8
!
interface FastEthernet0/9
!
interface FastEthernet0/10
!
interface FastEthernet0/11
!
interface FastEthernet0/12
!
interface FastEthernet0/13
!
interface FastEthernet0/14
!
interface FastEthernet0/15
!
interface FastEthernet0/16
!
interface FastEthernet0/17
!
interface FastEthernet0/18
!
interface FastEthernet0/19
!
interface FastEthernet0/20
!
interface FastEthernet0/21
!
interface FastEthernet0/22
!
interface FastEthernet0/23
!
interface FastEthernet0/24
!
interface GigabitEthernet0/1
 ip dhcp snooping trust
 switchport mode trunk
 spanning-tree vlan 3 cost 80000
!
interface GigabitEthernet0/2
 ip dhcp snooping trust
 switchport mode trunk
 spanning-tree vlan 2 cost 80000
!
interface Vlan1
 no ip address
 shutdown
!
interface Vlan5
 ip address 10.14.5.6 255.255.255.0
!
ip default-gateway 10.14.5.2
!
!
!
!
line con 0
!
line vty 0 4
 login
line vty 5 15
 login
!
!
!
!
end
```

### Router0

```text
!
version 15.1
no service timestamps log datetime msec
no service timestamps debug datetime msec
no service password-encryption
!
hostname Router
!
!
!
!
!
!
!
!
ip cef
no ipv6 cef
!
!
!
!
license udi pid CISCO2911/K9 sn FTX1524X7V0-
!
!
!
!
!
!
!
!
!
!
!
!
!
spanning-tree mode pvst
!
!
!
!
!
!
interface GigabitEthernet0/0
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/1
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface GigabitEthernet0/2
 no ip address
 duplex auto
 speed auto
 shutdown
!
interface Vlan1
 no ip address
 shutdown
!
ip classless
!
ip flow-export version 9
!
!
!
!
!
!
!
line con 0
!
line aux 0
!
line vty 0 4
 login
!
!
!
end
```
