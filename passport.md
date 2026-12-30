# Технический паспорт учебной сети

### Как пользоваться паспортом

Если нужно проследить путь конкретного ПК, сначала найдите его в таблице конечных устройств. По таблице кабелей определите имя и номер порта коммутатора. По таблице VLAN сопоставьте сегмент, подсеть и шлюз. Для DHCP-клиента адрес в таблице аренд показывает сохранённую выдачу сервера. Текущий адрес после запуска смотрят на самом ПК через `ipconfig /all`. Если проверяете резервирование, используйте таблицу ролей HSRP и конфигурацию обоих L3. Для объяснений терминов и команд есть общий курс и отдельные лабораторные. [Общий курс](theory.md) · [Оглавление](README.md)

Вариант 14, домен `kalenkov.loc`, Cisco Packet Tracer 9.0.1. Разделы 1-13 описывают базовую сеть ЛР 8. Её состояние сверено 10 декабря 2026 года по `lab8.pkt`. История опирается на сохранения ЛР 3-8 и журнал работ.

Базовая сеть использует LACP trunk между двумя L3 и HSRPv2 для VLAN 2-6. Параметры устройств, DHCP-аренды и конфигурации IOS приведены по сохранению. Результаты проверок переключения шлюза записаны по журналу работ.

- [Текущее состояние основной сети, ЛР 12](#lab12)
- [Отдельный стенд ЛР 13, Снеговик OSPF](#lab13)
- [Статическая маршрутизация ЛР 11](#lab11)
- [Изменения ЛР 10](#lab10)
- [Состав, адресация и кабели](#topology)
- [Отдельный стенд ЛР 9](#lab9)
- [Пулы DHCP](#dhcp-pools)
- [EtherChannel](#etherchannel)
- [HSRP и проверки переключения](#hsrp)
- [История по сохранениям](#history)
- [Расхождения с методичками и проверки](#verification)
- [Полные конфигурации IOS](#ios-configs)

<a id="topology"></a>

## 1 Состав сети и имена устройств

| Имя в схеме | Hostname IOS | Модель | Назначение |
| --- | --- | --- | --- |
| Multilayer Switch2 | SW_L3_1 | 3650-24PS | VTP server, SVI .2, предпочтительный HSRP Active для VLAN 2-4 и 6 |
| Multilayer Switch1 | SW_L3_2 | 3650-24PS | VTP client, SVI .3, предпочтительный HSRP Active для VLAN 5 |
| Switch1 | SW_L2_1 | 2960-24TT | PC0 и PC1 |
| Switch2 | SW_L2_2 | 2960-24TT | PC2 и PC3 |
| Switch3 | SW_L2_3 | 2960-24TT | PC5 и PC4 |
| Router0 | Router | 2911 | Подключён, но не настроен для передачи трафика |
| Server0 | - | Server-PT | DHCP-сервер |
| PC0-PC5 | - | PC-PT | Шесть DHCP-клиентов |
| PC6 | - | PC-PT | ПК управления с DHCP |
| Power Distribution Device0 | - | Power Distribution Device | Вспомогательное устройство питания |

Всего 15 объектов устройств: 5 коммутаторов, 1 маршрутизатор, 1 сервер, 7 ПК и 1 устройство питания. В сетевой части 19 медных соединений, из них четыре входят в Po1. IOS L2-коммутаторов - 15.0, L3 - 16.3.2, Router0 - 15.1.

Удобный ориентир: Multilayer Switch2 в графическом поле - это SW_L3_1, а Multilayer Switch1 - SW_L3_2. Номер в подписи значка не совпадает с номером hostname.

## 2 VLAN и план адресации

| VLAN | Имя в файле | Подсеть | Диапазон хостов | Broadcast | VIP HSRP |
| --- | --- | --- | --- | --- | --- |
| 2 | buhgalter | 10.14.2.0/24 | 10.14.2.1-254 | 10.14.2.255 | 10.14.2.1 |
| 3 | qa | 10.14.3.0/24 | 10.14.3.1-254 | 10.14.3.255 | 10.14.3.1 |
| 4 | dev | 10.14.4.0/24 | 10.14.4.1-254 | 10.14.4.255 | 10.14.4.1 |
| 5 | managment | 10.14.5.0/24 | 10.14.5.1-254 | 10.14.5.255 | 10.14.5.1 |
| 6 | server | 10.14.6.0/24 | 10.14.6.1-254 | 10.14.6.255 | 10.14.6.1 |

VLAN 1 - default, SVI Vlan1 на коммутаторах выключен и не имеет IP. В базе также присутствуют стандартные VLAN 1002-1005. Написание managment сохранено как в проекте. VLAN 3 и 4 называются qa и dev; в методичке они названы hr и workers. Имена отделов адаптированы, номера VLAN сохранены.

Каждая из пяти проектных /24-подсетей содержит 254 допустимых адреса хостов. Маска интерфейса Server0 исправлена на 255.255.255.0 и согласована с VLAN 6. Все SVI и рабочие DHCP-пулы также используют /24.

| Устройство | SVI или интерфейс | IP и маска | Шлюз |
| --- | --- | --- | --- |
| SW_L3_1 | Vlan2-Vlan6 | 10.14.X.2 /24, X = 2…6 | Маршрутизация подключённых сетей |
| SW_L3_2 | Vlan2-Vlan6 | 10.14.X.3 /24, X = 2…6 | Маршрутизация подключённых сетей |
| SW_L2_1 | Vlan5 | 10.14.5.4 /24 | 10.14.5.2 |
| SW_L2_2 | Vlan5 | 10.14.5.5 /24 | 10.14.5.2 |
| SW_L2_3 | Vlan5 | 10.14.5.6 /24 | 10.14.5.2 |
| PC6 | FastEthernet0 | 10.14.5.11 /24, DHCP-аренда | 10.14.5.1 |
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
| SW_L3_1 | Gi1/0/5 | SW_L3_2 | Gi1/0/5 | Перекрёстный, Po1 |
| SW_L3_1 | Gi1/0/6 | SW_L3_2 | Gi1/0/6 | Перекрёстный, Po1 |
| SW_L3_1 | Gi1/0/7 | SW_L3_2 | Gi1/0/7 | Перекрёстный, Po1 |
| SW_L3_1 | Gi1/0/24 | SW_L3_2 | Gi1/0/24 | Перекрёстный, Po1 |
| SW_L2_3 | Gi0/2 | SW_L3_1 | Gi1/0/21 | Перекрёстный |
| SW_L2_1 | Gi0/2 | SW_L3_2 | Gi1/0/2 | Перекрёстный |
| SW_L2_2 | Gi0/2 | SW_L3_2 | Gi1/0/3 | Перекрёстный |

Дополнительные резервные соединения, пропущенные в старом паспорте: SW_L3_1 Gi1/0/21 ↔ SW_L2_3 Gi0/2; SW_L3_2 Gi1/0/2 ↔ SW_L2_1 Gi0/2; SW_L3_2 Gi1/0/3 ↔ SW_L2_2 Gi0/2.

| Коммутатор | Явно задан trunk | Подключённые порты без явного mode trunk |
| --- | --- | --- |
| SW_L3_1 | Gi1/0/1, Gi1/0/2, Po1 (Gi1/0/5-7 и Gi1/0/24) | Gi1/0/21; Gi1/0/4 к Router0 также без специальной настройки |
| SW_L3_2 | Gi1/0/1, Po1 (Gi1/0/5-7 и Gi1/0/24) | Gi1/0/2, Gi1/0/3 |
| Все три L2 | Gi0/1, Gi0/2 | Нет среди межкоммутаторных подключений |

На трёх резервных портах L3 нельзя записывать «настроен switchport mode trunk»: команды нет. Для Catalyst 3650 режим по умолчанию - dynamic auto, поэтому при trunk на другом конце возможно согласование через DTP. Рабочий режим надо смотреть через show interfaces trunk и show interfaces … switchport. По одному отсутствию команды нельзя объявлять эти линии неработающими.

Ни на одном коммутаторе нет ограничения switchport trunk allowed vlan 2-6. Поэтому «VLAN 2-6» - перечень используемых пользовательских VLAN, а не настроенный allowed list. Native VLAN явно не менялся.

[Cisco - режимы trunk и значения по умолчанию для Catalyst 3650](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst3650/software/release/16-3/configuration_guide/b_163_consolidated_3650_cg/b_163_consolidated_3650_cg_chapter_010001110.html)

## 4 Конечные устройства и DHCP аренды

| ПК | MAC | Режим | Аренда сервера или static IP | Шлюз | DNS |
| --- | --- | --- | --- | --- | --- |
| PC0 | 0060.7083.C2C1 | DHCP | 10.14.2.10 | 10.14.2.1 | 10.14.6.254 |
| PC1 | 0060.4729.0996 | DHCP | 10.14.3.10 | 10.14.3.1 | 10.14.6.254 |
| PC2 | 0030.F2D8.B4BC | DHCP | 10.14.4.10 | 10.14.4.1 | 10.14.6.254 |
| PC3 | 000A.F307.62DE | DHCP | 10.14.4.11 | 10.14.4.1 | 10.14.6.254 |
| PC4 | 0030.A30D.756E | DHCP | 10.14.3.12 | 10.14.3.1 | 10.14.6.254 |
| PC5 | 0030.F26B.9B66 | DHCP | 10.14.2.12 | 10.14.2.1 | 10.14.6.254 |
| PC6 | 0001.C79B.C358 | DHCP | 10.14.5.11 | 10.14.5.1 | 10.14.6.254 |

Поля текущего IP и маски на интерфейсах PC0-PC6 пусты в XML. IP в таблице получены из аренд Server0 по MAC. Шлюзы `.1` подтверждены в параметрах DHCP-пулов и сохранённых полях шлюза всех семи ПК. PC6 использует DHCP с ЛР 6. В итоговом файле его аренда - `10.14.5.11/24`, шлюз - `10.14.5.1`.

Server0: MAC 0001.C96A.D3EB; IP 10.14.6.254; маска 255.255.255.0; шлюз 10.14.6.2; собственный DNS-клиент не настроен. Маска /8 из предыдущей ревизии исправлена. Параметры HSRP для VLAN 6 приведены ниже.

## 5 VTP и межвлановая маршрутизация

| Параметр | Сохранённое значение |
| --- | --- |
| VTP domain | kalenkov.loc |
| VTP version | 1 |
| VTP server | SW_L3_1 |
| VTP clients | SW_L3_2, SW_L2_1, SW_L2_2, SW_L2_3 |
| Текущая ревизия базы | 120 на всех пяти коммутаторах |
| VTP password | Не задан |
| Пользовательские VLAN | 2, 3, 4, 5, 6 на всех пяти коммутаторах |

На обоих L3-коммутаторах в `lab8.pkt` включены `ip routing` и `ip cef`. Физические SVI SW_L3_1 используют `10.14.X.2/24`, SW_L3_2 - `10.14.X.3/24`. Группы HSRP предоставляют клиентам виртуальные адреса `10.14.X.1`.

На обоих L3-коммутаторах на Vlan2, Vlan3, Vlan4 и Vlan5 прописан ip helper-address 10.14.6.254. На Vlan6 helper отсутствует. После включения ip routing на SW_L3_2 настройка relay присутствует на двух маршрутизирующих устройствах; самостоятельный тест каждого пути relay не выполнялся.

Статических маршрутов и маршрутов по умолчанию в конфигурациях L3 нет. У Router0 интерфейсы Gi0/0-2 сохранены с `shutdown` и без IP-адресов. Канал к SW_L3_1 проложен физически. Выхода в Интернет в проекте нет.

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

[Cisco - значения DHCP Snooping по умолчанию на Catalyst 2960-X](https://www.cisco.com/c/en/us/td/docs/switches/lan/catalyst2960x/software/15-2_7_e/configuration_guide/b_1527e_consolidated_2960x_cg/m_sec_dhcp_cg.html)

В файлах flash L2-коммутаторов сохранены записи snooping-binding. Это дополнительное подтверждение ранее сформированных привязок, а не актуальный вывод оперативной таблицы после нового запуска:

### SW_L2_1 сохранённые привязки

```text
10.14.2.10 2 0060.7083.C2C1 0 FastEthernet0/1                            25e35911
10.14.3.10 3 0060.4729.0996 0 FastEthernet0/2                            1ab9d656
```

### SW_L2_2 сохранённые привязки

```text
10.14.4.10 4 0030.F2D8.B4BC 0 FastEthernet0/1                            54712644
10.14.4.11 4 000A.F307.62DE 0 FastEthernet0/2                            8e58c02c
```

### SW_L2_3 сохранённые привязки

```text
10.14.2.12 2 0030.F26B.9B66 0 FastEthernet0/1                            42564e4a
10.14.3.12 3 0030.A30D.756E 0 FastEthernet0/2                            b163d571
```

<a id="dhcp-pools"></a>

## 8 DHCP пулы и службы Server0

DHCP включён на FastEthernet0 Server0. Есть четыре рабочих пула и стандартный serverPool. Срок аренды в сохранённых параметрах - 86 400 000 мс, то есть 24 часа; reservations отсутствуют.

| Пул | Сеть и маска | Диапазон | Максимум | Шлюз | DNS |
| --- | --- | --- | --- | --- | --- |
| buhgalter_pool | 10.14.2.0 /24 | 10.14.2.10-10.14.2.59 | 50 | 10.14.2.1 | 10.14.6.254 |
| qa_pool | 10.14.3.0 /24 | 10.14.3.10-10.14.3.59 | 50 | 10.14.3.1 | 10.14.6.254 |
| dev_pool | 10.14.4.0 /24 | 10.14.4.10-10.14.4.59 | 50 | 10.14.4.1 | 10.14.6.254 |
| management_pool | 10.14.5.0 /24 | 10.14.5.10-10.14.5.59 | 50 | 10.14.5.1 | 10.14.6.254 |
| serverPool | 10.14.6.0 /24 | 10.14.6.0-10.14.6.254 | 255 | 0.0.0.0 | 0.0.0.0 |

serverPool теперь относится к 10.14.6.0/24, START_IP = 10.14.6.0, END_IP = 10.14.6.254, MAX_USERS = 255. Сохранённых аренд этого пула нет. Диапазон некорректен: включает адрес сети .0 и занятые .1 (VIP HSRP), .2 (SW_L3_1), .3 (SW_L3_2), .254 (Server0). Шлюз и DNS пула - 0.0.0.0. Следует определить, нужен ли DHCP в серверной VLAN, и ограничить диапазон свободными адресами. Текущая конфигурация не является безопасным пулом для VLAN 6; автоматическое изменение интерфейсных параметров сервера не гарантирует корректность стандартного пула.

В DHCP выдаётся DNS 10.14.6.254, однако DNS_SERVER/ENABLED на Server0 равен 0, база записей пуста. Поэтому настроена выдача адреса DNS, но не работающий DNS-сервис. Пинг по IP и разрешение имён - разные проверки.

Пулы VLAN 2-4 начинаются с .10 и захватывают часть резерва .4-.20 из VLAN-методички. В текущем файле это действительные параметры; при строгом следовании исходному IP-плану диапазоны следует согласовать, например начиная с .21. Это предложение для следующей ревизии, а не уже внесённое изменение.

<a id="history"></a>

## 9 История по сохранениям

| Сохранение | Подтверждённое состояние и изменения |
| --- | --- |
| [`lab3.pkt`](lab3.md) | Отдельная схема с шестью ПК в `192.168.10.0/24`, тремя L2 и одним L3, девятью кабелями. На Fa0/2-3 каждого L2 задано `maximum 2`, `violation protect`. На L3 созданы SVI VLAN 10/20/30. |
| [`lab4.pkt`](lab4.md) | Переход на схему варианта 14 с 13 медными линиями. VLAN 2-6, домен `kalenkov.loc`, VTP v1, ревизия 10. PC0-PC6 и Server0 имеют `/8`. SVI обоих L3 с `/24`; `ip routing` сохранён на SW_L3_1. |
| [`lab4_full.pkt`](lab4.md) | Сохраняет те же 13 соединений. PC0-PC6 исправлены на `/24`; Server0 всё ещё `/8`. На шести Fa0/1-2 выставлен Port Security. У SW_L2_3 Fa0/1 переведён во VLAN 2, Fa0/2 - во VLAN 3. Описания портов остались от прежней расстановки. Ревизия VTP 50. |
| [`lab5.pkt`](lab5.md) | Три новых резервных линии, всего 16. На L2 для Gi0/2 явно установлен trunk. Добавлены Rapid PVST+, приоритеты корня, port cost и PortFast/BPDU Guard. PC6 статический `10.14.5.100/24`, Server0 `/8`, маршрутизация по-прежнему только на SW_L3_1. Ревизия VTP 60. |
| [`lab6.pkt`](lab6.md) | Те же 16 линий. DHCP на Server0, relay на обоих L3, snooping на L2, PC0-PC6 настроены на DHCP. Маска Server0 `/24`. В текущем снимке VTP 90 и таблица аренд пуста. В ранее проверенном снимке VTP 80 и семь аренд. |
| [`lab7.pkt`](lab7.md) | Добавлены три кабеля. Вместе с существующим Gi1/0/24 они входят в LACP Po1. На обоих L3 заполнен `startup-config`. Пулы DHCP всё ещё выдают шлюз `.2`. VTP 110. |
| [`lab8.pkt`](lab8.md) | Po1 сохранён. На обоих L3 включён `ip cef` и записан HSRPv2 для VLAN 2-6 с VIP `.1` и preempt. Четыре рабочих пула DHCP переведены на `.1`. VTP 120. |

<a id="etherchannel"></a>

### ЛР 7. EtherChannel

На SW_L3_1 четыре интерфейса Gi1/0/5-7 и Gi1/0/24 используют `channel-group 1 mode active`, на SW_L3_2 те же интерфейсы - `channel-group 1 mode passive`. На участниках и на Po1 задан `switchport mode trunk`. Конфигурация проверена в приложении и подтверждена в `startup-config` обоих L3. Отдельная схема с двумя 2960-24TT и двумя линиями Fa0/1-2 описана в журнале. PAgP указан как запланированный стенд. [Команды и теория ЛР 7](lab7.md)

<a id="hsrp"></a>

### ЛР 8. HSRPv2 и виртуальные шлюзы

На обоих L3 на Vlan2-Vlan6 применены `standby version 2`, `standby X ip 10.14.X.1` и `standby X preempt`. Приоритет 110 у предпочтительного Active, у партнёра 100 по умолчанию. Конфигурации обоих L3 записаны в NVRAM.

| VLAN и группа | VIP | Предпочтительный Active, 110 | Предпочтительный Standby, 100 |
| --- | --- | --- | --- |
| 2 | `10.14.2.1` | SW_L3_1 | SW_L3_2 |
| 3 | `10.14.3.1` | SW_L3_1 | SW_L3_2 |
| 4 | `10.14.4.1` | SW_L3_1 | SW_L3_2 |
| 5 | `10.14.5.1` | SW_L3_2 | SW_L3_1 |
| 6 | `10.14.6.1` | SW_L3_1 | SW_L3_2 |

В строке VLAN 3 методички указан SW_L2_2. В сохранении и журнале SW_L3_1 имеет приоритет 110 для этой группы. Рабочие DHCP-пулы переведены со шлюза `.2` на `.1`. Собственный шлюз Server0 остался `10.14.6.2`, шлюз управления SW_L2_1-3 - `10.14.5.2`. `serverPool` по-прежнему содержит шлюз `0.0.0.0`.

По журналу работ `show standby brief` на обоих L3 подтвердил Active/Standby, 110/100, preempt и VIP. На DHCP-клиентах, включая PC6, проверили получение `.1`. При поочерёдном отключении L3 проверили смену роли. Замера времени сходимости и матрицы ping в журнале нет. [Команды и теория ЛР 8](lab8.md)

<a id="verification"></a>

## 10 Расхождения с методичками и состояние сети

| Приоритет | Факт в сохранённой сети | Что учесть |
| --- | --- | --- |
| Высокий | Server0 и SW_L2_1-3 используют статические шлюзы `.2` | Эти устройства продолжают зависеть от физических SVI SW_L3_1 |
| Средний | DNS-служба выключена, DHCP выдаёт её адрес | Если нужны имена - настроить DNS и записи, затем проверить |
| Высокий | serverPool 10.14.6.0-254 /24 включает адрес сети и занятые статические адреса | Определить назначение и ограничить пул свободными адресами |
| Средний | Три резервных L3-порта без mode trunk | Проверить согласованный режим; при необходимости задать явно |
| Средний | DHCP .10-.59 пересекает резерв .4-.20 | Согласовать с исходным IP-планом |
| Низкий | Description SW_L2_3 Fa0/1 и Fa0/2 перепутаны | Fa0/1 → PC5 buhgalter; Fa0/2 → PC4 qa |
| Выполнено | PC6 DHCP; аренда 10.14.5.11 /24 | Обновлено в паспорте |
| Выполнено | Server0 10.14.6.254 /24 | Маска согласована с VLAN 6 |
| Выполнено | SW_L3_2 ip routing в running-config и startup-config | Маршрутизация включена и сохранена |
| Учёт | Port Security на всех трёх L2 | Исправлено в этом паспорте |
| Учёт | Trust и rate limit на L3 отсутствуют | Не приписывать им защиту, которой нет |
| Учёт | `startup-config` на обоих L3 содержит настройки Po1 и HSRP | Для CEF в running-config записано `ip cef`, в startup-config - `no ip cef`. У трёх L2 и Router0 поле startup-config пусто |
| Проверка | Журнал подтверждает переключение роли HSRP | Время сходимости и сквозная связность отдельно не замерены |

## 11 Команды для быстрой проверки в Cisco

Команды предназначены для просмотра рабочего состояния. Поддержка отдельных вариантов синтаксиса зависит от устройства Packet Tracer.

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
| PC0-PC6 | ipconfig /all | Текущий адрес, маска, шлюз, DNS |
| Оба L3 | show etherchannel summary; show standby brief | Состояние EtherChannel и HSRP |

Минимальная проверка связности: PC0↔PC5, PC1↔PC4, PC2↔PC3 внутри VLAN; затем между VLAN и к 10.14.6.254. Отдельно проверить PC6, получение новых DHCP-аренд, DNS по имени при включённой службе и восстановление при отключении одного uplink. Потерю первых пакетов из-за ARP нужно отделять от устойчивого отказа. Проверку переключения при отключении линии выполняют на копии проекта.

## 12 Источники и контрольные суммы

- [Исходные Markdown-файлы GitHub, коммит `2430052`](https://github.com/Lavoris-Sec/seti/tree/2430052).
- Методичка `ip_адресация_деление_сети_на_подсети.docx` и готовый отчёт ЛР 2 из каталога `lab2` использованы для расчётной части в разделе [IPv4 и подсети](theory.md#ipv4).
- Методички `switching arp console l2 security.docx`, `лабораторная работа VLAN  4.0.docx`, `Лабораторая работа STP.docx` и `Изучение_протокола_DHCP_dhcp_relay_dhcp_snooping_mrk.docx` использованы в соответствующих практических разделах.
- Методички `[7] Лабораторная_работа_агрегиирование_каналов_2_0.docx` и `[8] FHRP Лаба.docx`, журнал команд и проверок пользователя.
- Сохранённые `.pkt` прочитаны локально с помощью [конвертера Packet Tracer](https://github.com/jeamxn/cisco-pka-to-xml). Просмотр не записывал данные в исходные файлы.

| Файл | Байты | SHA-256 |
| --- | ---: | --- |
| `lab3.pkt` | 68267 | `891e9b7fd804ba9ae1ab30feff76da083664cf7717d30872272b6fa780a8aef4` |
| `lab4.pkt` | 88760 | `ca9aca174fd01f8b1979d4455064a3e478f226b911211eeb7e32855e46d45667` |
| `lab4_full.pkt` | 92777 | `19648a980f369a79ca7be9ec1f931b8d16d4d5cfa1f9d41eb9e225de45a83829` |
| `lab5.pkt` | 94998 | `496a4b64b7f842f65c69034c8972dc3fead4a5595a8090c0faa6957f1491ba67` |
| `lab6.pkt` | 97207 | `cd6ac17e43a662f13850627b398af257f35c2a7190d2c08476651547fa4578b8` |
| `lab7.pkt` | 98544 | `7cddbb528e8910d1e3fadfa5eb46c48d70f5997c8d0c2d7e2e0195624be312dd` |
| `lab8.pkt` | 99792 | `21f8b94f7c2be15e0516857fb65152b5414f7ae4b50a62a03bc56ad091fff01f` |
| `lab9.pkt` | 56440 | `918aa4e580824227ebf04bb3c017a051a1f38e51d15fec0176530b44e0b51d8c` |
| `lab10.pkt` | 105984 | `d960fdce90f015a6f1e530938957e62a5088ff1fcc1281dbf83554c6f159739e` |
| `lab11.pkt` | 109604 | `e3585dc2b2976b6e0eb71c6a2778b84189f8ea64c0f95f80416e18dc4ba8aa71` |
| `lab12.pkt` | 112980 | `fdb924b7392f1d7cd7b0216055d64e300e470c67ca852d5ddc01496b79f8bf04` |
| `OSPF-Snowman-13-Dot.pkt` | 83169 | `b51023a3676ac9b90dd28190268e09d72052187497b967ba7a9618bec9b458ac` |

<a id="ios-configs"></a>

## 13 Конфигурации устройств основной сети lab8.pkt

Ниже полный текст RUNNINGCONFIG каждого IOS-устройства из `lab8.pkt`. VLAN database и VTP учитываются отдельно в разделах выше: не все параметры Packet Tracer представлены в running-config. Команды приведены как снимок сохранённого состояния.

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
ip cef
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
interface Port-channel1
 switchport mode trunk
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
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet1/0/6
 switchport mode trunk
 channel-group 1 mode active
!
interface GigabitEthernet1/0/7
 switchport mode trunk
 channel-group 1 mode active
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
 channel-group 1 mode active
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
 standby version 2
 standby 2 ip 10.14.2.1
 standby 2 priority 110
 standby 2 preempt
!
interface Vlan3
 mac-address 0010.11e9.2702
 ip address 10.14.3.2 255.255.255.0
 ip helper-address 10.14.6.254
 standby version 2
 standby 3 ip 10.14.3.1
 standby 3 priority 110
 standby 3 preempt
!
interface Vlan4
 mac-address 0010.11e9.2703
 ip address 10.14.4.2 255.255.255.0
 ip helper-address 10.14.6.254
 standby version 2
 standby 4 ip 10.14.4.1
 standby 4 priority 110
 standby 4 preempt
!
interface Vlan5
 mac-address 0010.11e9.2704
 ip address 10.14.5.2 255.255.255.0
 ip helper-address 10.14.6.254
 standby version 2
 standby 5 ip 10.14.5.1
 standby 5 preempt
!
interface Vlan6
 mac-address 0010.11e9.2705
 ip address 10.14.6.2 255.255.255.0
 standby version 2
 standby 6 ip 10.14.6.1
 standby 6 priority 110
 standby 6 preempt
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
ip cef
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
interface Port-channel1
 switchport mode trunk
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
 switchport mode trunk
 channel-group 1 mode passive
!
interface GigabitEthernet1/0/6
 switchport mode trunk
 channel-group 1 mode passive
!
interface GigabitEthernet1/0/7
 switchport mode trunk
 channel-group 1 mode passive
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
 channel-group 1 mode passive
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
 standby version 2
 standby 2 ip 10.14.2.1
 standby 2 preempt
!
interface Vlan3
 mac-address 0002.17c4.b802
 ip address 10.14.3.3 255.255.255.0
 ip helper-address 10.14.6.254
 standby version 2
 standby 3 ip 10.14.3.1
 standby 3 preempt
!
interface Vlan4
 mac-address 0002.17c4.b803
 ip address 10.14.4.3 255.255.255.0
 ip helper-address 10.14.6.254
 standby version 2
 standby 4 ip 10.14.4.1
 standby 4 preempt
!
interface Vlan5
 mac-address 0002.17c4.b804
 ip address 10.14.5.3 255.255.255.0
 ip helper-address 10.14.6.254
 standby version 2
 standby 5 ip 10.14.5.1
 standby 5 priority 110
 standby 5 preempt
!
interface Vlan6
 mac-address 0002.17c4.b805
 ip address 10.14.6.3 255.255.255.0
 standby version 2
 standby 6 ip 10.14.6.1
 standby 6 preempt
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


<a id="lab9"></a>

## 14 Отдельный стенд ЛР 9. Telnet и SSHv2

Файл `lab9.pkt` содержит отдельную сеть управления `192.168.1.0/24` на двух Cisco 2960-24TT с IOS 15.0. Таблицы адресов и 19 соединений основной сети выше относятся к `lab8.pkt`.

### Подключения

| Сторона A | Порт A | Сторона B | Порт B | Тип кабеля | Назначение |
| --- | --- | --- | --- | --- | --- |
| `PC0` | `Fa0` | `SW_MGMT_1` (`Switch2`) | `Fa0/1` | Прямой | Рабочая станция администратора |
| `SW_MGMT_1` (`Switch2`) | `Fa0/2` | `SW_MGMT_2` (`Switch1`) | `Fa0/1` | Перекрёстный | Межкоммутаторный линк (`trunk`) |
| `SW_MGMT_2` (`Switch1`) | `Fa0/3` | `PC1` | `Fa0` | Прямой | Клиентский порт (`VLAN 3`) |
| `SW_MGMT_2` (`Switch1`) | `Fa0/4` | `PC2` | `Fa0` | Прямой | Клиентский порт (`VLAN 4`) |

### План IP-адресации (`192.168.1.0/24`)

| Устройство | Hostname IOS | Интерфейс | IP-адрес | Маска | Режим |
| --- | --- | --- | --- | --- | --- |
| `PC0` | - | `FastEthernet0` | `192.168.1.1` | `255.255.255.0` | Static |
| `Switch2` | `SW_MGMT_1` | `Vlan1` | `192.168.1.2` | `255.255.255.0` | Static (SVI управления) |
| `Switch1` | `SW_MGMT_2` | `Vlan1` | `192.168.1.3` | `255.255.255.0` | Static (SVI управления) |
| `PC1` | - | `FastEthernet0` | - | - | В порту `Fa0/3` (`VLAN 3`) |
| `PC2` | - | `FastEthernet0` | - | - | В порту `Fa0/4` (`VLAN 4`) |

В сохранении PC1 и PC2 имеют пустые поля IP и маски, DHCP выключен. На SW_MGMT_2 созданы VLAN 3 и 4 с именами `vlan3` и `vlan4`. Оба конца межкоммутаторного кабеля настроены как trunk.

На обоих устройствах подтверждены домен `kalenkov.loc`, SSHv2, пользователь `kalenkov` и `login local` на VTY 0-15. Текущая конфигурация каждого коммутатора совпадает с загрузочной. Команды `privilege 15` и `transport input all` указаны в журнале, в тексте сохранённой конфигурации они явно не отображаются.

По отчёту ЛР 9 на обоих устройствах пароль пользователя `kalenkov` и пароль `enable secret` равны `<LAB_PASSWORD>`.

По отчёту после согласования trunk исчезла ошибка PVID. На обоих коммутаторах созданы ключи RSA 1024 бит. С PC0 при проверке адреса .3 пришли три ответа из четырёх. Через SSH администратор назначил порты VLAN 3 и 4 и сохранил настройки. Отдельный результат входа по Telnet в журнале отсутствует. [Команды, объяснения и проверки ЛР 9](lab9.md)

<a id="lab10"></a>

## 15 Основная сеть после ЛР 10

[Команды и порядок настройки](lab10.md) · [Теория](theory.md#aaa) · [Базовые конфигурации ЛР 8](#ios-configs)

Проект `lab10.pkt` продолжает `lab8.pkt`. Состав устройств и все 19 кабельных соединений совпадают, включая номера портов. Схема отдельной ЛР 9 сюда не переносилась. Для состояния на конец ЛР 10 используйте раздел 13 с изменениями ниже. Источники этого раздела включают методичку ЛР 10 по SYSLOG, NTP и AAA, журнал работы и сохранённый проект.

### 15.1 Server0 и учётные данные

Server0, `10.14.6.254/24`. Включены AAA, EAP-MD5, SYSLOG и NTP. Порт аутентификации RADIUS UDP 1645. Общий ключ пяти клиентов `<RADIUS_KEY>`. В базе AAA две пары логин / пароль, `kalenkov` / `<LAB_PASSWORD>` и `<SECOND_USER>` / `<SECOND_PASSWORD>`. На PC0-PC5 и для входа с PC6 использовали `kalenkov` / `<LAB_PASSWORD>`.

| Клиент RADIUS | IP в Network Configuration | Роль |
| --- | --- | --- |
| SW_L2_1 | 10.14.5.4 | PC0 и PC1 |
| SW_L2_2 | 10.14.5.5 | PC2 и PC3 |
| SW_L2_3 | 10.14.5.6 | PC5 и PC4 |
| SW_L3_1 | 10.14.6.2 | Ядро, адрес Vlan6 |
| SW_L3_2 | 10.14.6.3 | Ядро, адрес Vlan6 |

### 15.2 Аренды Server0 и допуск конечных устройств

Адреса сопоставлены по MAC из раздела с DHCP. Маска /24. Шлюз каждого ПК остаётся виртуальным адресом .1 своей подсети. После перезапуска текущую выдачу уточняйте через `ipconfig /all`.

| ПК | Подключение | VLAN | IP в ЛР 8 | IP в ЛР 10 | 802.1X |
| --- | --- | --- | --- | --- | --- |
| PC0 | SW_L2_1 Fa0/1 | 2 | 10.14.2.10 | 10.14.2.13 | MD5 |
| PC1 | SW_L2_1 Fa0/2 | 3 | 10.14.3.10 | 10.14.3.13 | MD5 |
| PC2 | SW_L2_2 Fa0/1 | 4 | 10.14.4.10 | 10.14.4.12 | MD5 |
| PC3 | SW_L2_2 Fa0/2 | 4 | 10.14.4.11 | 10.14.4.11 | MD5 |
| PC4 | SW_L2_3 Fa0/2 | 3 | 10.14.3.12 | 10.14.3.11 | MD5 |
| PC5 | SW_L2_3 Fa0/1 | 2 | 10.14.2.12 | 10.14.2.11 | MD5 |
| PC6 | SW_L3_2 Gi1/0/23 | 5 | 10.14.5.11 | 10.14.5.11 | Выключен |

На Server0 клиент 802.1X также выключен.

### 15.3 Изменения IOS относительно раздела 13

| Область | Состояние в lab10.pkt |
| --- | --- |
| Все пять устройств | `service timestamps log datetime msec` вместо отключённых меток времени, `ntp server 10.14.6.254`, `logging 10.14.6.254`, `logging trap debugging` |
| Вход | `aaa new-model`, `aaa authentication login default group radius local`. Прежний отдельный `login` на VTY исчез |
| VTY 0-4 и 5-15 | `transport input ssh`, `access-class FOR_SSH_ADMIN in`. Стандартный ACL содержит `permit 10.14.5.0 0.0.0.255` |
| Три L2 | `ip default-gateway 10.14.5.1` вместо 10.14.5.2, домен `kalenkov.loc`, SSHv2 и локальный пользователь `kalenkov` с паролем `<LAB_PASSWORD>` по журналу |
| RADIUS на L2 | `radius-server host 10.14.6.254 auth-port 1645 key <RADIUS_KEY>` |
| Допуск на L2 | `aaa authentication dot1x default group radius`, `aaa authorization network default group radius`, `dot1x system-auth-control`. На Fa0/1 и Fa0/2 включены `authentication port-control auto` и `dot1x pae authenticator` |
| RADIUS на обоих L3 | Два описания с именами `RADIUS_SRV` и `10.14.6.254` указывают на один адрес 10.14.6.254, UDP 1645, ключ `<RADIUS_KEY>` |
| Пересылка пакетов на L3 | В обоих сохранённых конфигах `ip cef` сменилось на `no ip cef`. Причина изменения Cisco Express Forwarding в журнале не указана |

### 15.4 Проверки и расхождения

- По журналу сначала включили AAA и ограничили VTY. После обрыва сеанса на L2 проверили SSH, добавили домен, RSA 1024, SSHv2 и локальную запись с `privilege 15`. В сохранённом тексте локальной записи уровень явно не показан.
- На L3 ограничение VTY присутствует. Домен, `ip ssh version 2` и локальный пользователь в тексте обеих конфигураций отсутствуют. Наличие ключей и готовность SSH нужно проверить через `show ip ssh` и вход с PC6. Локальный резерв на L3 не подтверждён.
- В журнале указаны подключения с PC6 к 10.14.5.4, .5 и .6, проверка SYSLOG и 0% потерь при ping 10.14.6.2 с рабочих ПК после допуска. Вывод проверки синхронизации NTP не приложен.
- На каждом из пяти коммутаторов сохранённые `running-config` и `startup-config` совпадают при сравнении непустых строк без отступов.

<a id="lab11"></a>

## 16 Основная сеть после ЛР 11. Статическая маршрутизация

[Команды и диагностика](lab11.md) · [Принципы маршрутизации](theory.md#static-routing) · [Предыдущая версия](#lab10)

Вариант 14, `kalenkov.loc`, Packet Tracer 9.0.1. Сверено по `lab11.pkt`, техническому отчёту и разделу «Задание для вашей сети» методички № 11. Разделы 1-13 описывают ЛР 8, раздел 15 содержит изменения ЛР 10. Ниже приведены изменения на конец ЛР 11.

### 16.1 Состав и кабели

В файле 16 объектов, включая 5 коммутаторов, 2 ISR4331, Server0, 7 ПК и устройство питания. Всего 20 сетевых соединений. Удалены Router0 (2911) и его кабель к SW_L3_1 Gi1/0/4. Добавлены два стыка с маской 255.255.255.252.

| Сеть | Сторона ядра | Сторона ISR4331 | Broadcast |
| --- | --- | --- | --- |
| 10.14.7.0/30 | SW_L3_1 Gi1/0/10, 10.14.7.2 | Router2 Gi0/0/0, 10.14.7.1 | 10.14.7.3 |
| 10.14.7.4/30 | SW_L3_2 Gi1/0/10, 10.14.7.6 | Router1 Gi0/0/0, 10.14.7.5 | 10.14.7.7 |

SW_L3_1 подписан Multilayer Switch2, SW_L3_2 подписан Multilayer Switch1. На обоих Gi1/0/10 заданы `no switchport`, IP по таблице, `duplex auto` и `speed auto`. На обоих ISR имя IOS одинаковое, `Router`. Для идентификации используйте подпись в схеме и IP. На Gi0/0/1 и Gi0/0/2 обоих ISR адреса не назначены.

### 16.2 Статические маршруты

В конфигурациях 18 команд `ip route`. Для пяти сетей VLAN каждый ISR содержит пять отдельных записей /24. Ниже они сгруппированы для чтения. Точные команды по устройствам приведены в [ЛР 11](lab11.md).

| Узел | Назначение | Следующий узел | AD | Назначение пути |
| --- | --- | --- | --- | --- |
| SW_L3_1 | 0.0.0.0/0 | 10.14.7.1 | 1 | Основной через Router2 |
| SW_L3_1 | 0.0.0.0/0 | 10.14.6.3 | 10 | Резерв через SW_L3_2 |
| SW_L3_1 | 10.14.7.4/30 | 10.14.6.3 | 1 | Стык Router1 |
| SW_L3_2 | 0.0.0.0/0 | 10.14.7.5 | 1 | Основной через Router1 |
| SW_L3_2 | 0.0.0.0/0 | 10.14.6.2 | 10 | Резерв через SW_L3_1 |
| SW_L3_2 | 10.14.7.0/30 | 10.14.6.2 | 1 | Стык Router2 |
| Router2 | 10.14.X.0/24, X от 2 до 6 | 10.14.7.2 | 1 | VLAN 2-6 |
| Router2 | 10.14.7.4/30 | 10.14.7.2 | 1 | Стык Router1 |
| Router1 | 10.14.X.0/24, X от 2 до 6 | 10.14.7.6 | 1 | VLAN 2-6 |
| Router1 | 10.14.7.0/30 | 10.14.7.6 | 1 | Стык Router2 |

В методичке для SW_L3_1 дан пример через 10.N.5.3. Фактически оба резервных пути проходят через VLAN 6. Внешней сети за ISR в файле нет. Маршруты по умолчанию описывают выход из ядра в сторону ISR.

### 16.3 Конечные узлы и службы

Маска ПК /24. Аренды Server0 сопоставлены по MAC. Фактический адрес после запуска может измениться. В VLAN 2, 3, 4 и 6 предпочтителен SW_L3_1, в VLAN 5 предпочтителен SW_L3_2. Приоритеты HSRPv2 остаются 110 и 100.

| ПК | MAC | Аренда ЛР 10 | Аренда ЛР 11 | Шлюз HSRP |
| --- | --- | --- | --- | --- |
| PC0 | 0060.7083.C2C1 | 10.14.2.13 | 10.14.2.12 | 10.14.2.1 |
| PC1 | 0060.4729.0996 | 10.14.3.13 | 10.14.3.13 | 10.14.3.1 |
| PC2 | 0030.F2D8.B4BC | 10.14.4.12 | 10.14.4.10 | 10.14.4.1 |
| PC3 | 000A.F307.62DE | 10.14.4.11 | 10.14.4.12 | 10.14.4.1 |
| PC4 | 0030.A30D.756E | 10.14.3.11 | 10.14.3.10 | 10.14.3.1 |
| PC5 | 0030.F26B.9B66 | 10.14.2.11 | 10.14.2.11 | 10.14.2.1 |
| PC6 | 0001.C79B.C358 | 10.14.5.11 | 10.14.5.10 | 10.14.5.1 |

- На PC6 появился профиль 802.1X с записью `kalenkov` / `<LAB_PASSWORD>`. Порт Gi1/0/23 SW_L3_2 остаётся обычным access-портом VLAN 5 без команд 802.1X.
- Текущие конфигурации трёх L2 совпадают с ЛР 10. У SW_L2_3 описания Fa0/1 и Fa0/2 перепутаны. По кабелям Fa0/1 ведёт к PC5 в VLAN 2, Fa0/2 к PC4 в VLAN 3.
- На обоих L3 остались `ip helper-address 10.14.6.254` на Vlan4 и прямое подключение к сети Server0 через Vlan6. По отчёту dev_pool начинается с 10.14.4.10, максимум 50 адресов, шлюз 10.14.4.1, DNS 10.14.6.254.
- На пяти коммутаторах текущие и загрузочные конфигурации совпадают. На обоих ISR после удаления отступов и пустых строк отличается только строка `version` (15.4 в running-config и 16.6.4 в startup-config). Адреса и маршруты присутствуют в обеих версиях.

### 16.4 Результаты по журналу ЛР 11

| Проверка | Результат и принятые меры |
| --- | --- |
| Router2 ↔ Router1, Router2 ↔ PC3 | Успешный обмен |
| PC0 ↔ PC1, PC1 ↔ PC4, PC3 ↔ PC4, PC3 ↔ PC5 | Успешный обмен |
| PC5 → PC0 | Связь восстановлена после перезапуска Fa0/1-2 SW_L2_3 и перемотки времени |
| PC3 → PC6 | Связь восстановлена после включения клиента 802.1X. Причинная связь с допуском на порту не установлена |
| PC2 | После адреса APIPA 169.254.180.188 проверили trunk, HSRP, relay и DHCP, очистили привязки Snooping, повторно настроили порт и перезапустили ПК. Адресация восстановлена |
| SW_L2_2 → 10.14.4.1 | 4 ответа из 5. В отчёте первую потерю связывают с ARP |

В отчёте нет отдельного вывода `show ip route` при отключённом основном стыке. Успешный ping между ISR показывает достижимость по более точным маршрутам /30. Проверка резервного /0 описана в [ЛР 11](lab11.md) как отдельный опыт.

<a id="lab12"></a>

## 17 Основная сеть после ЛР 12. EIGRP

[Порядок перехода с ЛР 11](lab12.md) · [Общий курс](theory.md#eigrp) · [Предыдущие маршруты](#lab11)

Вариант 14, Packet Tracer 9.0.1. Выполнен раздел 5.2 методички № 12. Источники сведений о настройках и арендах приведены в разделе 12 с контрольными суммами. Результаты ICMP взяты из окна PDU List при проверке проекта.

### 17.1 Устройства и стыки

К схеме ЛР 11 добавлен ISP (2911) и три соединения. В текущем файле 18 объектов и 23 сетевых кабеля. В число объектов входят устройство питания и отдельный Router0 (Router-PT-Empty) без портов и кабелей. При проверке ICMP этого пустого корпуса ещё не было. Он не участвует в обмене. Рабочие конфигурации пяти узлов маршрутизации совпадают с проверенной версией.

| Сеть /30 | Первый конец | Второй конец |
| --- | --- | --- |
| 10.14.7.0/30 | SW_L3_1 Gi1/0/10, 10.14.7.2 | Router2 Gi0/0/0, 10.14.7.1 |
| 10.14.7.4/30 | SW_L3_2 Gi1/0/10, 10.14.7.6 | Router1 Gi0/0/0, 10.14.7.5 |
| 10.14.7.8/30 | Router2 Gi0/0/2, 10.14.7.9 | Router1 Gi0/0/2, 10.14.7.10 |
| 132.14.1.0/30 | ISP Gi0/0, 132.14.1.1 | Router2 Gi0/0/1, 132.14.1.2 |
| 132.14.2.0/30 | ISP Gi0/1, 132.14.2.1 | Router1 Gi0/0/1, 132.14.2.2 |

Gi0/0/2 обоих ISR4331 оснащены GLC-LH-SMD, между ними одномодовое волокно. Порты Gi0/0/1 подключены к ISP медными перекрёстными кабелями. Использованы встроенные слоты ISR вместо HWIC на 2911 из примера. На ISR имена IOS теперь соответствуют подписям Router2 и Router1.

### 17.2 Маршрутизация

18 прежних статических маршрутов из раздела 16.2 сняты. На L3 статических маршрутов нет. На каждом ISR остался один новый /0, который распространяется в EIGRP командой `redistribute static metric 100000 100 255 1 1500`.

| Устройство | Loopback1 /32 и Router ID | Сети EIGRP AS 14 помимо Loopback | Статический путь |
| --- | --- | --- | --- |
| SW_L3_1 | 10.14.0.1 | VLAN 2-6, 10.14.7.0/30 | Нет |
| SW_L3_2 | 10.14.0.2 | VLAN 2-6, 10.14.7.4/30 | Нет |
| Router2 | 10.14.0.3 | 10.14.7.0/30 и 10.14.7.8/30 | 0.0.0.0/0 через 132.14.1.1 |
| Router1 | 10.14.0.4 | 10.14.7.4/30 и 10.14.7.8/30 | 0.0.0.0/0 через 132.14.2.1 |
| ISP | Нет | В EIGRP не участвует | 10.14.0.0/16 через 132.14.1.2 с AD 1 и через 132.14.2.2 с AD 10 |

На обоих L3 пассивны Vlan1, Vlan2, Vlan3, Vlan4 и Vlan6. Vlan5 и Gi1/0/10 допускают соседство. Роли HSRP и конфигурация коммутаторов доступа сохранены. Сети провайдера не включены в `network`.

### 17.3 AAA и адресация

Server0 (10.14.6.254) обслуживает семь клиентов RADIUS. К пяти записям раздела 15 добавлены Router2 (10.14.7.1) и Router1 (10.14.7.5). На ISR применён список `aaa authentication login default group radius local` для консоли и VTY 0-4. Именованный RADIUS_SRV и описание по IP ссылаются на один Server0, UDP 1645. Учебная запись и общий ключ указаны в [шаге 7 ЛР 12](lab12.md). Отдельный вход через RADIUS не проверялся.

| ПК | Аренда ЛР 11 | Аренда ЛР 12 | Шлюз |
| --- | --- | --- | --- |
| PC0 | 10.14.2.12 | 10.14.2.13 | 10.14.2.1 |
| PC1 | 10.14.3.13 | 10.14.3.11 | 10.14.3.1 |
| PC2 | 10.14.4.10 | 10.14.4.11 | 10.14.4.1 |
| PC3 | 10.14.4.12 | 10.14.4.10 | 10.14.4.1 |
| PC4 | 10.14.3.10 | 10.14.3.13 | 10.14.3.1 |
| PC5 | 10.14.2.11 | 10.14.2.11 | 10.14.2.1 |
| PC6 | 10.14.5.10 | 10.14.5.10 | 10.14.5.1 |

Аренды сопоставлены по MAC. Маска ПК /24. Server0 сохранил статический шлюз 10.14.6.2. После перезапуска IP клиента может измениться. Именно поэтому в первой строке PDU вместо старого адреса PC3 теперь используется фиксированный IP Server0.

<a id="pdu12"></a>

### 17.4 Проверки ICMP после повторного открытия

| № PDU | Откуда | Куда | IP назначения | Последний статус |
| --- | --- | --- | --- | --- |
| 0 | PC2 | Server0 | 10.14.6.254 | Successful |
| 1 | Router2 | Router1 | 10.14.7.5 | Successful |
| 2 | Router1 | Router2 | 10.14.7.9 | Successful |
| 3 | Router2 | Server0 | 10.14.6.254 | Successful |
| 4 | Router1 | SW_L3_1 | 10.14.0.1 | Successful |
| 5 | Server0 | Router1 | 10.14.0.4 | Successful |
| 6 | PC6 | Router2 | 10.14.0.3 | Successful |
| 7 | Server0 | ISP | 132.14.1.1 | Successful |
| 8 | PC6 | ISP | 132.14.2.1 | Successful |

Некоторые запросы потребовали повторной отправки. Таблица отражает последний результат в проверочном сеансе. После открытия проекта статус может быть пустым до нового запуска Fire. Сценарий подтверждает доступность указанных адресов. Отключение линий, фактическое переключение на запасной путь и вход по AAA отдельно не проверялись.

### 17.5 Что добавлено к разделу 5.2

Задание требует стыки с ISP, Loopback, замену внутренней статики на EIGRP, два выхода по умолчанию, перераспределение, пассивные SVI и AAA. Для реализации выбраны AS 14, явные Router ID по адресам Loopback, имена ISR и начальная метрика. Для возврата пакетов на ISP добавлены основной и резервный пути к 10.14.0.0/16. Для входа добавлена локальная резервная запись. Для проверки оставлен сценарий из девяти PDU. Отдельная учебная схема из первой части методички не собиралась.

<a id="lab13"></a>

## 18 Отдельный стенд ЛР 13. Снеговик OSPF

[Команды всех устройств](lab13.md) · [Протокол проверок](lab13.md#results13) · [Общий курс](theory.md#ospf13)

`OSPF-Snowman-13-Dot.pkt`, вариант 14. Это самостоятельная сеть. Её адреса и роли не заменяют состояние корпоративного проекта ЛР 12. Пункт 5.6 об исключении оптики из OSPF действует только для второй схемы методички.

### 18.1 Состав и роли

25 объектов, включая 12 маршрутизаторов 2911, два Router-PT-Empty, Switch0 (2960-24TT), пять ПК, Server0, Cloud0 и три устройства питания. Имена Router0-Router13 в схеме соответствуют именам IOS R0-R13. В файле сохранены рабочая и загрузочная конфигурации всех 14 маршрутизаторов. После исключения отступов и пустых строк они совпадают. На Switch0 отдельная startup-config отсутствует, настроек специальной коммутации для этого сегмента не требуется.

| Участок | Устройства | Назначение |
| --- | --- | --- |
| Area 0 | R0, R1, R2, R3 | Оптическое кольцо, стыки 100.65.14.x |
| Area 1 | R1, R5, R6, R12, R13 | Обычная зона, сети PC2, PC3 и PC4 |
| Area 2 | R3, R9, R10 | NSSA, на R3 включён no-summary |
| Area 3 | R2, R7, R8 | Stub, на R2 включён no-summary |
| EIGRP AS 1 | R9, R10, R11 | Серверная сеть 10.14.4.0/24 |
| Провайдер | R4 | Стык R0 с ISP, 132.14.12.0/30 |

На R0-R3 установлено по два HWIC-1GE-SFP с GLC-LH-SMD. На R12 и R13 стоят по две карты PT-ROUTER-NM-1CGE и две PT-ROUTER-NM-1CFE. На всех 12 участниках OSPF процесс 1 и опорная скорость 1000 Мбит/с. В Area 1 используется прямой канал Fa9/0 между R12 и R13, а также гигабитный путь через R5.

<a id="links13"></a>

### 18.2 Все кабели и адреса

Gi обозначает GigabitEthernet, Fa обозначает FastEthernet. Прочерк в поле IP обозначает отсутствие IP на данном порту. Сеть 10.14.4.0/24 показана на двух участках из-за промежуточного коммутатора.

| Узел и порт | IP первого | Узел и порт | IP второго | Сеть | Среда |
| --- | --- | --- | --- | --- | --- |
| R0 Gi0/0/0 | 100.65.14.1 | R1 Gi0/0/0 | 100.65.14.2 | 100.65.14.0/30 | Оптика |
| R1 Gi0/1/0 | 100.65.14.5 | R3 Gi0/1/0 | 100.65.14.6 | 100.65.14.4/30 | Оптика |
| R3 Gi0/0/0 | 100.65.14.9 | R2 Gi0/0/0 | 100.65.14.10 | 100.65.14.8/30 | Оптика |
| R2 Gi0/1/0 | 100.65.14.13 | R0 Gi0/1/0 | 100.65.14.14 | 100.65.14.12/30 | Оптика |
| R4 Gi0/1 | - | Cloud0 Ethernet6 | - | Кабель к Cloud0 | Медь |
| R12 Fa9/0 | 100.64.14.14 | R13 Fa9/0 | 100.64.14.13 | 100.64.14.12/30 | Медь |
| R13 Fa8/0 | 10.14.3.1 | PC4 Fa0 | 10.14.3.2 | 10.14.3.0/24 | Медь |
| R0 Gi0/0 | 132.14.12.2 | R4 Gi0/0 | 132.14.12.1 | 132.14.12.0/30 | Медь |
| R12 Gi1/0 | 100.64.14.1 | R5 Gi0/2 | 100.64.14.2 | 100.64.14.0/30 | Медь |
| R5 Gi0/0 | 100.64.14.5 | R13 Gi0/0 | 100.64.14.6 | 100.64.14.4/30 | Медь |
| R13 Gi1/0 | 100.64.14.9 | R6 Gi0/1 | 100.64.14.10 | 100.64.14.8/30 | Медь |
| R6 Gi0/0 | 100.64.14.17 | R1 Gi0/0 | 100.64.14.18 | 100.64.14.16/30 | Медь |
| R12 Gi0/0 | 10.14.1.1 | PC3 Fa0 | 10.14.1.2 | 10.14.1.0/24 | Медь |
| R2 Gi0/0 | 100.66.14.1 | R7 Gi0/1 | 100.66.14.2 | 100.66.14.0/30 | Медь |
| R2 Gi0/1 | 100.66.14.5 | R8 Gi0/1 | 100.66.14.6 | 100.66.14.4/30 | Медь |
| R5 Gi0/1 | 10.14.2.1 | PC2 Fa0 | 10.14.2.2 | 10.14.2.0/24 | Медь |
| R7 Gi0/2 | 100.66.14.9 | R8 Gi0/2 | 100.66.14.10 | 100.66.14.8/30 | Медь |
| R7 Gi0/0 | 172.16.14.1 | PC0 Fa0 | 172.16.14.2 | 172.16.14.0/24 | Медь |
| R8 Gi0/0 | 192.168.14.1 | PC1 Fa0 | 192.168.14.2 | 192.168.14.0/24 | Медь |
| R3 Gi0/0 | 100.67.14.1 | R9 Gi0/0 | 100.67.14.2 | 100.67.14.0/30 | Медь |
| R3 Gi0/1 | 100.67.14.10 | R10 Gi0/1 | 100.67.14.9 | 100.67.14.8/30 | Медь |
| R9 Gi0/2 | 100.67.14.5 | R10 Gi0/2 | 100.67.14.6 | 100.67.14.4/30 | Медь |
| R9 Gi0/1 | 100.68.14.1 | R11 Gi0/2 | 100.68.14.2 | 100.68.14.0/30 | Медь |
| R10 Gi0/0 | 100.68.14.9 | R11 Gi0/1 | 100.68.14.10 | 100.68.14.8/30 | Медь |
| R11 Gi0/0 | 10.14.4.1 | Switch0 Gi0/1 | - | 10.14.4.0/24 | Медь |
| Switch0 Fa0/1 | - | Server0 Fa0 | 10.14.4.2 | 10.14.4.0/24 | Медь |

### 18.3 Пути за пределы зон

| Узел | Запись | Роль |
| --- | --- | --- |
| R0 | /0 через 132.14.12.1, `default-information originate` | Объявление выхода в сторону ISP |
| R4 | 10.14.0.0/16, 172.16.14.0/24 и 192.168.14.0/24 через 132.14.12.2 | Ответы в сети конечных устройств |
| R2 | `area 3 stub no-summary` | Ограничение межзональных объявлений в Area 3 |
| R3 | `area 2 nssa no-summary` | Граница NSSA и магистрали |
| R9 | `redistribute eigrp 1 metric-type 1 subnets` | Ввод маршрутов EIGRP с типом 1 |
| R10 | `redistribute eigrp 1 subnets` | Ввод маршрутов EIGRP с типом 2 по умолчанию |
| R11 | /0 через 100.68.14.1 и 100.68.14.9 с AD 1 и 5 соответственно | Основной и запасной выходы серверной сети |

### 18.4 Проверка и границы результата

Адреса на противоположных концах нумерованных линий согласованы. Повторяющихся IP не найдено. Все шесть шлюзов конечных узлов соответствуют адресам маршрутизаторов. В Cisco запущены 12 сохранённых строк ICMP, они охватывают семь разных направлений. У всех строк последний статус Successful. [Таблица первых и повторных попыток](lab13.md#results13).

До R4 подтверждён путь к 132.14.12.1. У Gi0/1 в сторону Cloud0 нет IP. На R12 при смене опорной скорости 1000 → 100 → 1000 Мбит/с метрика сети PC4 составила 12 → 11 → 12. При отключении Gi0/1/0 на R0 маршрут к сети PC0 прошёл через R1 с метрикой 14. После включения восстановились соседство FULL с R2 и маршрут через R2 с метрикой 12. [Измерения в CLI](lab13.md#results13). Корпоративная схема из пунктов 5.2-5.6, DNS Google и веб-серверы находятся в [lab14.pkt](#lab14).


<a id="lab14"></a>
## 19. Корпоративная часть ЛР 13 и ЛР 14

[Подготовка, OSPF, DNS](lab13.md#corp13) · [Команды BGP и результаты](lab14.md)

Проект `lab14.pkt` продолжает `lab12.pkt`. Схема «Снеговик» осталась в отдельном файле. Сверка ЛР 12 касается раздела 5.2. Конфигурации ядра, двух ISR и провайдера перед доработкой совпадали с данными, использованными для ЛР 12. В исходном сохранении дополнительно присутствовал пустой Router0 без кабелей. В ЛР 14 он убран.

### 19.1. Подключения

Ниже приведены 28 соединений от корпоративных ISR и дальше. Ещё 20 проводных соединений корпоративной сети унаследованы из ЛР 12. В таблице показаны адреса маршрутизаторов. На прямых стыках маршрутизаторов применяется /30, на общем сегменте МТС 180.14.1.0/24 и в серверных сетях применяется /24. Сеть HOME к домашнему роутеру использует /30.

| Первый порт | Второй порт | Кабель |
| --- | --- | --- |
| Router2 Gi0/0/1 (134.14.1.2) | ISP Gi0/0 (134.14.1.1) | Straight-Through |
| Router1 Gi0/0/1 (134.14.2.2) | ISP Gi0/1 (134.14.2.1) | Straight-Through |
| Router2 Gi0/0/2 (10.14.7.9) | Router1 Gi0/0/2 (10.14.7.10) | Оптика |
| ISP Gi0/0/0 (170.14.1.2) | MTS Gi0/0/0 (170.14.1.1) | Оптика |
| MTS Gi0/1/0 (170.14.2.2) | BEL Gi0/0/0 (170.14.2.1) | Оптика |
| BEL Gi0/1/0 (142.14.4.2) | GOOGLE Gi0/1/0 (142.14.4.1) | Оптика |
| GOOGLE Gi0/0 (142.14.2.2) | G-DNS Gi0/1 (142.14.2.1) | Straight-Through |
| GOOGLE Gi0/1 (142.14.3.1) | G-WEB Gi0/2 (142.14.3.2) | Straight-Through |
| G-DNS Gi0/0 (142.14.1.2) | G-WEB Gi0/0 (142.14.1.1) | Straight-Through |
| BEL Gi0/0 (160.14.1.1) | BEL-WEB Gi0/0 (160.14.1.2) | Straight-Through |
| BEL Gi0/1 (160.14.2.1) | BEL-BY Gi0/1 (160.14.2.2) | Straight-Through |
| BEL-BY Gi0/0 (160.14.3.1) | BEL-WEB Gi0/1 (160.14.3.2) | Straight-Through |
| G-DNS Gi0/2 (8.8.8.1) | DNS Fa0 | Straight-Through |
| G-WEB Gi0/1 (142.250.120.1) | google.com Fa0 | Straight-Through |
| BEL-BY Gi0/2 (93.85.84.1) | beltelecom.by Fa0 | Straight-Through |
| MTS Gi0/1 (217.21.61.1) | mts.by Fa0 | Straight-Through |
| SW-WEB Gi0/1 | BEL-WEB Gi0/2 (178.124.129.1) | Cross-Over |
| SW-WEB Fa0/1 | onliner.by Fa0 | Straight-Through |
| SW-WEB Fa0/2 | kufar.by Fa0 | Straight-Through |
| SW-MTS Gi0/1 | MTS Gi0/2 (180.14.1.1) | Straight-Through |
| SW-MTS Gi0/2 | BORISOV Gi0/2 (180.14.1.2) | Straight-Through |
| SW-MTS Fa0/1 | HOME Gi0/1 (180.14.1.3) | Straight-Through |
| SW-OFFICE Gi0/1 | BORISOV Gi0/1 (172.16.14.1) | Straight-Through |
| SW-OFFICE Fa0/1 | PC7 Fa0 | Straight-Through |
| SW-OFFICE Fa0/2 | PC8 Fa0 | Straight-Through |
| SW-OFFICE Fa0/3 | PC9 Fa0 | Straight-Through |
| SW-HOME Gi0/1 | HOME Gi0/2 (100.65.14.1) | Straight-Through |
| SW-HOME Gi0/2 | Wireless Router0 Internet | Straight-Through |

### 19.2. Конечные устройства

| Узел | IPv4 /24 | Шлюз |
| --- | --- | --- |
| DNS | 8.8.8.8 | 8.8.8.1 |
| beltelecom.by | 93.85.84.143 | 93.85.84.1 |
| google.com | 142.250.120.138 | 142.250.120.1 |
| kufar.by | 178.124.129.157 | 178.124.129.1 |
| mts.by | 217.21.61.177 | 217.21.61.1 |
| onliner.by | 178.124.129.12 | 178.124.129.1 |
| PC7 | 172.16.14.2 | 172.16.14.1 |
| PC8 | 172.16.14.3 | 172.16.14.1 |
| PC9 | 172.16.14.4 | 172.16.14.1 |

DNS 8.8.8.8 содержит пять записей A для доменных имён из таблицы. Wireless Router0 подключён к SW-HOME по Internet. На WAN задан адрес 100.65.14.2/30, шлюз 100.65.14.1, DNS 8.8.8.8. На LAN работает DHCP. Laptop0 связан по Wi-Fi, адрес на проверке 192.168.0.100/24. Дополнительной трансляции на HOME нет.

### 19.3. Автономные системы

| Маршрутизатор | AS | Что объявлено в BGP |
| --- | --- | --- |
| ISP (A1) | 65401 | 134.14.1.0/30, 134.14.2.0/30 |
| MTS | 65402 | 180.14.1.0/24, 217.21.61.0/24, 100.65.14.0/30 |
| BEL | 65403 | 93.85.84.0/24, 178.124.129.0/24 |
| GOOGLE | 65404 | 8.8.8.0/24, 142.250.120.0/24 |

На BEL и GOOGLE маршруты из BGP передаются в OSPF 1. На BORISOV и HOME используются маршруты по умолчанию через 180.14.1.1. На MTS в `show ip bgp` девять лучших путей. Из них три сети объявлены локально, ещё шесть получены от соседей.

<a id="home-changes14"></a>

### 19.4. Изменения для Laptop0 и итоговая проверка

| Узел | Изменение | Контроль |
| --- | --- | --- |
| HOME, OSPF 1 | Добавлена `network 100.65.14.0 0.0.0.3 area 0` | MTS изучил сеть /30 через 180.14.1.3 на Gi0/2, метрика 2 |
| MTS, BGP 65402 | Добавлена `network 100.65.14.0 mask 255.255.255.252` | В `show ip bgp` у префикса стоит `*>` |
| Wireless Router0, LAN | Начало пула DHCP изменено с 192.168.0.1 на 192.168.0.100, лимит оставлен равным 1 | Адрес шлюза 192.168.0.1 больше не входит в пул |
| Laptop0, Wireless0 | Автоматическое получение параметров IPv4 | 192.168.0.100/24, шлюз 192.168.0.1, DNS 8.8.8.8 |

По сравнению с рисунком в п. 5.2 в BGP добавлена только сеть HOME `100.65.14.0/30`. Сети LAN `192.168.0.0/24` и BORISOV `172.16.14.0/24` не объявлены. PAT на HOME не добавлялся. На HOME и MTS выполнена `write memory`, обе новые команды проверены в running-config и startup-config сохранённого проекта.

С Laptop0 открылись все пять сайтов по именам. Ответы ICMP получены для 15 из 15 пар внешних серверов. [Адреса страниц и направления проверок](lab14.md#checks14).

Размер `lab14.pkt` составляет 235902 байт. SHA-256 `dbd4d355f3b993bf02e2818944740ebf1fe635e246c29f57ae580deee1525dbf`.
