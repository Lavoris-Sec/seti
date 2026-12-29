# ЛР 13. Межзонная маршрутизация OSPF. Стенд «Снеговик»

[Оглавление](README.md) · [Кабели и адреса](passport.md#lab13) · [Общий курс](theory.md#ospf13) · [Результаты проверки](#results13)

**Вариант 14.** Файл `OSPF-Snowman-13-Dot.pkt`, Cisco Packet Tracer 9.0.1. Это отдельная схема из первой части методички «Снеговик OSPF». Внутри неё аббревиатура R с числом обозначает имя IOS. Например, Router12 показывает приглашение `R12#`. Номера на рисунке преподавателя местами другие. Сопоставляйте узлы по сетям и соседям.

**Цель работы.** Научиться передавать маршруты между областями OSPF, сравнить стоимость путей, подключить сеть EIGRP и проверить, куда доходят пакеты из разных областей.

[К корпоративной части 5.2-5.6](#corp13)

## Что нужно понять перед настройкой

Возьмём PC0 в сети 172.16.14.0/24 и Server0 в сети 10.14.4.0/24. Компьютер знает только свой шлюз 172.16.14.1. У его шлюза R7 нет необходимости хранить все внешние сети, поскольку выходом из области служит R2. Дальше ядру нужен путь к серверу. Этот путь сообщают R9 и R10, которые участвуют и в OSPF, и в EIGRP. Для ответа серверу также нужен маршрут к PC0.

| Участок | Устройства | Назначение |
| --- | --- | --- |
| Area 0 | R0, R1, R2, R3 | Оптическое кольцо, стыки 100.65.14.x |
| Area 1 | R1, R5, R6, R12, R13 | Обычная зона, сети PC2, PC3 и PC4 |
| Area 2 | R3, R9, R10 | NSSA, на R3 включён no-summary |
| Area 3 | R2, R7, R8 | Stub, на R2 включён no-summary |
| EIGRP AS 1 | R9, R10, R11 | Серверная сеть 10.14.4.0/24 |
| Провайдер | R4 | Стык R0 с ISP, 132.14.12.0/30 |

## Команды и действия в Packet Tracer

### 1. Собрать топологию

В готовом проекте перейдите к [проверкам](#checks13). Следующие команды предназначены для повторения на чистом стенде. Они восстановлены по сохранённой рабочей конфигурации, без служебных строк IOS. При проверке временно менялись только опорная скорость R12 и состояние порта R0. Оба параметра возвращены к исходным значениям.

1. Для R12 и R13 используйте Router-PT-Empty с двумя гигабитными и двумя FastEthernet-модулями на каждом. Номера интерфейсов зависят от слотов.
2. Остальные 12 маршрутизаторов имеют модель 2911. Для четырёх оптических стыков кольца на каждом из R0-R3 установлены две платы HWIC-1GE-SFP с GLC-LH-SMD. При замене плат выключайте питание устройства в Physical.
3. Подключите кабели по [таблице 26 соединений](passport.md#links13). Для каждой линии /30 выделено два рабочих адреса. Сети конечных устройств имеют маску /24.
4. На ПК и сервере откройте Desktop → IP Configuration и выберите Static. На Switch0 достаточно обычной коммутации между R11 и Server0.

| Узел | IP /24 | Шлюз |
| --- | --- | --- |
| PC0 | 172.16.14.2 | 172.16.14.1 |
| PC1 | 192.168.14.2 | 192.168.14.1 |
| PC2 | 10.14.2.2 | 10.14.2.1 |
| PC3 | 10.14.1.2 | 10.14.1.1 |
| PC4 | 10.14.3.2 | 10.14.3.1 |
| Server0 | 10.14.4.2 | 10.14.4.1 |

### 2. Провайдер и магистраль Area 0

R4 хранит обратные пути к сетям ПК и сервера. На R0 сначала задаётся статический путь через 132.14.12.1, затем `default-information originate` сообщает другим участникам OSPF о выходе по умолчанию. На R1, R2 и R3 сразу показаны итоговые настройки всех их областей. Настройки `no-summary` нужны только на границах соответствующих специальных зон.

#### Router4 (R4)

```text
enable
configure terminal
hostname R4
interface GigabitEthernet0/0
 ip address 132.14.12.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 no shutdown
exit
ip route 10.14.0.0 255.255.0.0 132.14.12.2
ip route 172.16.14.0 255.255.255.0 132.14.12.2
ip route 192.168.14.0 255.255.255.0 132.14.12.2
end
write memory
```

#### Router0 (R0)

```text
enable
configure terminal
hostname R0
interface GigabitEthernet0/0
 ip address 132.14.12.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/0/0
 ip address 100.65.14.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1/0
 ip address 100.65.14.14 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 132.14.12.1
router ospf 1
 log-adjacency-changes
 auto-cost reference-bandwidth 1000
 network 100.65.14.0 0.0.0.3 area 0
 network 100.65.14.12 0.0.0.3 area 0
 default-information originate
exit
end
write memory
```

#### Router1 (R1)

```text
enable
configure terminal
hostname R1
interface GigabitEthernet0/0
 ip address 100.64.14.18 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/0/0
 ip address 100.65.14.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1/0
 ip address 100.65.14.5 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 auto-cost reference-bandwidth 1000
 network 100.65.14.0 0.0.0.3 area 0
 network 100.65.14.4 0.0.0.3 area 0
 network 100.64.14.16 0.0.0.3 area 1
exit
end
write memory
```

#### Router2 (R2)

```text
enable
configure terminal
hostname R2
interface GigabitEthernet0/0
 ip address 100.66.14.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 100.66.14.5 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/0/0
 ip address 100.65.14.10 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1/0
 ip address 100.65.14.13 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 area 3 stub no-summary
 auto-cost reference-bandwidth 1000
 network 100.65.14.8 0.0.0.3 area 0
 network 100.65.14.12 0.0.0.3 area 0
 network 100.66.14.0 0.0.0.3 area 3
 network 100.66.14.4 0.0.0.3 area 3
exit
end
write memory
```

#### Router3 (R3)

```text
enable
configure terminal
hostname R3
interface GigabitEthernet0/0
 ip address 100.67.14.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 100.67.14.10 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/0/0
 ip address 100.65.14.9 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1/0
 ip address 100.65.14.6 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 area 2 nssa no-summary
 auto-cost reference-bandwidth 1000
 network 100.65.14.4 0.0.0.3 area 0
 network 100.65.14.8 0.0.0.3 area 0
 network 100.67.14.0 0.0.0.3 area 2
 network 100.67.14.8 0.0.0.3 area 2
exit
end
write memory
```

### 3. Обычная Area 1

R1 уже соединяет Area 1 с магистралью. R6 ведёт к R13. Между R12 и R13 есть прямой FastEthernet и обход через R5 по двум гигабитным участкам. Это место для опыта со стоимостью пути.

#### Router6 (R6)

```text
enable
configure terminal
hostname R6
interface GigabitEthernet0/0
 ip address 100.64.14.17 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 100.64.14.10 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 auto-cost reference-bandwidth 1000
 network 100.64.14.8 0.0.0.3 area 1
 network 100.64.14.16 0.0.0.3 area 1
exit
end
write memory
```

#### Router5 (R5)

```text
enable
configure terminal
hostname R5
interface GigabitEthernet0/0
 ip address 100.64.14.5 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 10.14.2.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 100.64.14.2 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 passive-interface GigabitEthernet0/1
 auto-cost reference-bandwidth 1000
 network 100.64.14.0 0.0.0.3 area 1
 network 100.64.14.4 0.0.0.3 area 1
 network 10.14.2.0 0.0.0.255 area 1
exit
end
write memory
```

#### Router12 (R12)

```text
enable
configure terminal
hostname R12
interface GigabitEthernet0/0
 ip address 10.14.1.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet1/0
 ip address 100.64.14.1 255.255.255.252
 no shutdown
exit
interface FastEthernet9/0
 ip address 100.64.14.14 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 passive-interface GigabitEthernet0/0
 auto-cost reference-bandwidth 1000
 network 100.64.14.0 0.0.0.3 area 1
 network 100.64.14.12 0.0.0.3 area 1
 network 10.14.1.0 0.0.0.255 area 1
exit
end
write memory
```

#### Router13 (R13)

```text
enable
configure terminal
hostname R13
interface GigabitEthernet0/0
 ip address 100.64.14.6 255.255.255.252
 no shutdown
exit
interface GigabitEthernet1/0
 ip address 100.64.14.9 255.255.255.252
 no shutdown
exit
interface FastEthernet8/0
 ip address 10.14.3.1 255.255.255.0
 no shutdown
exit
interface FastEthernet9/0
 ip address 100.64.14.13 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 passive-interface FastEthernet8/0
 auto-cost reference-bandwidth 1000
 network 100.64.14.4 0.0.0.3 area 1
 network 100.64.14.8 0.0.0.3 area 1
 network 100.64.14.12 0.0.0.3 area 1
 network 10.14.3.0 0.0.0.255 area 1
exit
end
write memory
```

### 4. Area 3, Stub

Внутренние R7 и R8 используют `area 3 stub`. На пограничном R2 действует `area 3 stub no-summary`. Внутренние узлы сохраняют свои сети и получают маршрут по умолчанию для выхода из зоны.

#### Router7 (R7)

```text
enable
configure terminal
hostname R7
interface GigabitEthernet0/0
 ip address 172.16.14.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 100.66.14.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 100.66.14.9 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 area 3 stub
 passive-interface GigabitEthernet0/0
 auto-cost reference-bandwidth 1000
 network 100.66.14.0 0.0.0.3 area 3
 network 100.66.14.8 0.0.0.3 area 3
 network 172.16.14.0 0.0.0.255 area 3
exit
end
write memory
```

#### Router8 (R8)

```text
enable
configure terminal
hostname R8
interface GigabitEthernet0/0
 ip address 192.168.14.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 100.66.14.6 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 100.66.14.10 255.255.255.252
 no shutdown
exit
router ospf 1
 log-adjacency-changes
 area 3 stub
 passive-interface GigabitEthernet0/0
 auto-cost reference-bandwidth 1000
 network 100.66.14.4 0.0.0.3 area 3
 network 100.66.14.8 0.0.0.3 area 3
 network 192.168.14.0 0.0.0.255 area 3
exit
end
write memory
```

### 5. Серверный сегмент EIGRP и Area 2, NSSA

На R11 есть основной выход через 100.68.14.1 и запасной через 100.68.14.9 с дистанцией 5. На R9 и R10 сети EIGRP передаются в OSPF. У R9 задан тип 1, у R10 тип 2 применяется по умолчанию. Команда `no auto-summary` приведена для явного отключения классового суммирования по примеру методички. При настройке по умолчанию IOS может не отобразить эту строку.

#### Router11 (R11)

```text
enable
configure terminal
hostname R11
interface GigabitEthernet0/0
 ip address 10.14.4.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 100.68.14.10 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 100.68.14.2 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 100.68.14.1
ip route 0.0.0.0 0.0.0.0 100.68.14.9 5
router eigrp 1
 no auto-summary
 passive-interface GigabitEthernet0/0
 network 100.68.14.0 0.0.0.3
 network 100.68.14.8 0.0.0.3
 network 10.14.4.0 0.0.0.255
exit
end
write memory
```

#### Router9 (R9)

```text
enable
configure terminal
hostname R9
interface GigabitEthernet0/0
 ip address 100.67.14.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 100.68.14.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 100.67.14.5 255.255.255.252
 no shutdown
exit
router eigrp 1
 no auto-summary
 network 100.68.14.0 0.0.0.3
exit
router ospf 1
 log-adjacency-changes
 area 2 nssa
 redistribute eigrp 1 metric-type 1 subnets
 auto-cost reference-bandwidth 1000
 network 100.67.14.0 0.0.0.3 area 2
 network 100.67.14.4 0.0.0.3 area 2
exit
end
write memory
```

#### Router10 (R10)

```text
enable
configure terminal
hostname R10
interface GigabitEthernet0/0
 ip address 100.68.14.9 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 100.67.14.9 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 100.67.14.6 255.255.255.252
 no shutdown
exit
router eigrp 1
 no auto-summary
 network 100.68.14.8 0.0.0.3
exit
router ospf 1
 log-adjacency-changes
 area 2 nssa
 redistribute eigrp 1 subnets
 auto-cost reference-bandwidth 1000
 network 100.67.14.8 0.0.0.3 area 2
 network 100.67.14.4 0.0.0.3 area 2
exit
end
write memory
```

<a id="checks13"></a>

### 6. Проверить готовую сеть

На участниках OSPF выполните команды в привилегированном режиме. Это инструкция для повторения проверки. Приведённые ниже ожидания отделены от фактических результатов ICMP.

```text
show ip interface brief
show ip ospf neighbor
show ip ospf interface
show ip ospf database
show ip route
show ip route ospf
```

- На R0 проверьте наличие статического /0 и соседей кольца. На R1 найдите связи с Area 0 и Area 1.
- На R12 сравните `show ip route 10.14.3.0` и `traceroute 10.14.3.2`. Посмотрите, выбран ли R5 с адресом 100.64.14.2.
- На R7 найдите `O*IA 0.0.0.0/0` и маршруты внутри Area 3. На R9 и R10 дополнительно выполните `show ip eigrp neighbors`, `show ip route eigrp` и `show ip protocols`. Сеть 10.14.4.0/24 должна приходить от R11.
- На R11 проверьте `show ip route`. Более высокая административная дистанция второго статического пути объясняет, почему при исправном первом пути резерв обычно виден только в конфигурации.

<a id="results13"></a>

## Что показал запуск в Cisco

В окне Realtime раскрыт Toggle PDU List Window. В столбце Fire запускались сохранённые ICMP-запросы. У каждого направления ниже указан первый наблюдавшийся результат и последний статус. Повторяющиеся строки относятся к тем же адресам.

| Откуда | Куда | Назначение | Строк PDU | Первая попытка | Итог |
| --- | --- | --- | --- | --- | --- |
| PC0 | PC2 | 10.14.2.2 | 2 | Failed | Successful |
| PC0 | Server0 | 10.14.4.2 | 2 | Failed | Successful |
| PC3 | PC4 | 10.14.3.2 | 2 | Failed | Successful |
| PC3 | PC0 | 172.16.14.2 | 1 | Successful | Successful |
| PC0 | PC1 | 192.168.14.2 | 2 | Failed | Successful |
| Server0 | PC2 | 10.14.2.2 | 1 | Successful | Successful |
| PC0 | R4 | 132.14.12.1 | 2 | Failed | Successful |

Все 12 строк завершились успешно. Пять направлений потребовали повтора. Во время первых запросов устройства могли узнавать MAC через ARP или завершать обмен маршрутами. Без записи событий Simulation конкретная причина первых потерь неизвестна.

### Измерения на R12 и R0 в CLI

На R12 оба соседства с R5 и R13 находились в состоянии FULL. Для сравнения путей только на R12 временно изменили опорную скорость. Остальные маршрутизаторы сохранили 1000 Мбит/с. Поэтому этот опыт показывает влияние изменения на одном узле.

```text
show ip ospf neighbor
show ip route 10.14.3.0
configure terminal
router ospf 1
 auto-cost reference-bandwidth 100
end
show ip route 10.14.3.0
configure terminal
router ospf 1
 auto-cost reference-bandwidth 1000
end
show ip route 10.14.3.0
```

| Опорная скорость R12 | Метрика до 10.14.3.0/24 | Следующие узлы в выводе Packet Tracer |
| --- | --- | --- |
| 1000 Мбит/с до опыта | 12 | 100.64.14.2 через Gi1/0 |
| 100 Мбит/с | 11 | 100.64.14.13 через Fa9/0 и 100.64.14.2 через Gi1/0 |
| 1000 Мбит/с после опыта | 12 | 100.64.14.2 через Gi1/0 |

При значении 100 симулятор вывел две записи с метрикой 11. По сумме стоимостей напрямую получается 1 + 10 = 11, через R5 получается 1 + 1 + 10 = 12. В таблице приведён наблюдавшийся вывод. Распределение пакетов между путями не измерялось.

Для опыта с отказом использовали `show ip route 100.65.14.12` на R12 и `show ip route 172.16.14.0` на R0. Сразу после отключения запись на R12 ещё была видна. После пересчёта IOS сообщил `% Subnet not in table`. Во время отключения с R12 отправили `ping 172.16.14.2` и получили 5 ответов из 5.

| Состояние Gi0/1/0 на R0 | Маршрут R0 до сети PC0 | Сеть 100.65.14.12/30 на R12 |
| --- | --- | --- |
| Отключён, после пересчёта | Через R1, 100.65.14.2, Gi0/0/0, метрика 14 | Отсутствует |
| Восстановлен, после пересчёта | Через R2, 100.65.14.13, Gi0/1/0, метрика 12 | Снова через 100.64.14.2, метрика 6 |

После `no shutdown` на R0 наблюдались INIT, 2WAY и FULL. Сначала восстанавливается связь с соседом, затем обновляется таблица. На R12 сеть сервера 10.14.4.0/24 отображалась как `O E1 [110/26]`.

## Теория для защиты

### Как читать строки конфигурации

`router ospf 1` создаёт локальный процесс. В `network 100.65.14.0 0.0.0.3 area 0` первые два числа задают диапазон локальных адресов .0-.3, а последнее число задаёт область. Команда включает OSPF на подходящих интерфейсах. `passive-interface` позволяет сообщить о сети ПК другим маршрутизаторам и прекратить поиск соседей на клиентском порту.

### Почему обход через R5 выгоднее прямого кабеля

При `auto-cost reference-bandwidth 1000` исходная величина составляет 1000 Мбит/с. На R12 выход Fa9/0 к R13 имеет стоимость 10, а Gi1/0 к R5 стоит 1. Дальше R5 достигает R13 по Gi0/0 стоимостью 1. К обоим вариантам добавляется выход R13 Fa8/0 в LAN PC4 стоимостью 10. Получаем 20 напрямую и 12 через R5. Это расчёт по настройкам. Сам ping не показывает пройденные узлы.

### Зачем нужны два пограничных маршрутизатора у сервера

R9 и R10 изучают сеть Server0 по EIGRP. Оба вводят её в OSPF, поэтому оба выполняют роль ASBR. На R9 `redistribute eigrp 1 metric-type 1 subnets` учитывает внутреннюю стоимость до точки ввода. На R10 `redistribute eigrp 1 subnets` задаёт тип 2 по умолчанию. Ключевое слово `subnets` позволяет переносить маршруты подсетей. Обратное перераспределение OSPF в EIGRP не задано. Для ответов R11 использует статический выход.

### Как повторить опыт с отказом из методички

Перед отключением сохраните вывод `show ip route` на R12, R7 и R9. На R0 временно отключите Gi0/1/0, ведущий к R2 в сети 100.65.14.12/30. Сравните таблицы после сходимости. Затем обязательно восстановите интерфейс.

```text
enable
configure terminal
interface GigabitEthernet0/1/0
 shutdown
end
```

```text
configure terminal
interface GigabitEthernet0/1/0
 no shutdown
end
show ip ospf neighbor
```

В Area 1 ожидается изменение записи об отключённой сети. В Area 3 и Area 2 при `no-summary` отдельная запись о ней изначально не требуется. Сравнивайте префиксы и следующие узлы. В первом опыте измерения проводились на R0 и R12. При повторном отключении дополнительно сравнили вывод `show ip route ospf` на R7 и R9 до отказа и после исчезновения подсети на R12.

| Устройство | До и во время отказа |
| --- | --- |
| R7, Area 3 | Сохранился маршрут O*IA 0.0.0.0/0 [110/2] через 100.66.14.1 (R2) |
| R9, Area 2 | Сохранился маршрут O*IA 0.0.0.0/0 [110/2] через 100.67.14.1 (R3) |

В обеих таблицах нет отдельной записи о 100.65.14.12/30 ни до обрыва, ни во время него. Для внешних направлений достаточно знать выход из области. На R9 команда `show ip route eigrp` также показала маршрут D 10.14.4.0/24 [90/3072] через 100.68.14.2. Именно так R9 узнаёт серверную сеть от R11.

### На что обратить внимание при сдаче

1. **Почему до ISP есть ответ, а Интернет не доказан?** 132.14.12.1 принадлежит R4. Его Gi0/1 подключён к Cloud0 без IP. За облаком нет проверенного внешнего ресурса.
2. **Почему нельзя запрещать OSPF на кольце этого стенда?** Оптические интерфейсы образуют Area 0 по первой схеме. Ограничение пункта 5.6 относится ко второй корпоративной модели.
3. **Выполнена ли вся методичка?** Подтверждена конфигурация первой схемы и связность по семи направлениям. Изменение стоимости и отказ линии проверены в CLI. Вторая модель из пунктов 5.2-5.6 находится в `lab14.pkt` и описана ниже.

<a id="corp13"></a>
## Корпоративная часть ЛР 13, пункты 5.2-5.6

Откройте `lab14.pkt`. В этом файле сохранён итог двух последовательных работ. Здесь разбираем построение схемы и OSPF. [В ЛР 14](lab14.md) добавляется связь между провайдерами. Адреса разных стендов могут совпадать, так как «Снеговик» физически отделён от корпоративной сети.

### 5.2 и 5.3. Сборка и адреса

Основа взята из [ЛР 12](lab12.md). Сохраняются VLAN, HSRP, EIGRP 14, AAA и оптический стык двух ISR. В этой части заменяем число 40 в адресах рисунка на 14. Для выхода к A1 на рисунке указан первый октет 134. Поэтому на обоих ISR и на ISP заменяем старые стыки 132.14.1.0/30 и 132.14.2.0/30 вместе с зависящими от них статическими маршрутами. В исходной ЛР 12 остаётся её адресация.

1. В [паспорте](passport.md#lab14) приведены пары портов и типы кабелей. ISP обозначает A1. На пограничных Cisco 2911 оптические стыки используют HWIC-1GE-SFP и GLC-LH-SMD. При установке модулей отключите питание, затем снова включите.
2. В Desktop → IP Configuration задайте статические адреса по таблице. Маска 255.255.255.0, DNS внешних серверов 8.8.8.8. Для сети между HOME и домашним роутером используется отдельная маска 255.255.255.252.
3. На Wireless Router0 в Config → Internet выберите Static. Введите 100.65.14.2, маску 255.255.255.252, шлюз 100.65.14.1 и DNS 8.8.8.8. В локальной сети шлюз 192.168.0.1. На Laptop0 установлен WPC300N и выбран DHCP.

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

### 5.4 и 5.5. DNS и страницы

На сервере DNS откройте Services → DNS, включите службу. Для каждого из пяти доменов из таблицы создайте A Record по соответствующему IPv4 и нажмите Add. На каждом веб-сервере откройте Services → HTTP, включите службу, выберите edit у index.html, измените заголовок и адрес, сохраните через Save. Пример для Onliner.

```html
<html><center><font size='+2' color='blue'>ONLINER.BY</font><hr>178.124.129.12</center></html>
```

### 5.6. Команды для повторения на основе ЛР 12

Блоки ниже описывают настройку по конфигурациям устройств. На уже настроенном стенде достаточно команд проверки. Сначала поднимите интерфейсы, затем сверьте соседей внутри каждой группы. Линии из оптики между автономными системами остаются вне OSPF. Маршруты по умолчанию HOME и BORISOV приведены в ЛР 14.

#### Router2

```text
enable
configure terminal
no ip route 0.0.0.0 0.0.0.0 132.14.1.1
interface GigabitEthernet0/0/1
 ip address 134.14.1.2 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 134.14.1.1
end
write memory
```

#### Router1

```text
enable
configure terminal
no ip route 0.0.0.0 0.0.0.0 132.14.2.1
interface GigabitEthernet0/0/1
 ip address 134.14.2.2 255.255.255.252
 no shutdown
exit
ip route 0.0.0.0 0.0.0.0 134.14.2.1
end
write memory
```

#### ISP

```text
enable
configure terminal
no ip route 10.14.0.0 255.255.0.0 132.14.1.2
no ip route 10.14.0.0 255.255.0.0 132.14.2.2 10
interface GigabitEthernet0/0
 ip address 134.14.1.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 134.14.2.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/0/0
 ip address 170.14.1.2 255.255.255.252
 no shutdown
exit
ip route 10.14.0.0 255.255.0.0 134.14.1.2
ip route 10.14.0.0 255.255.0.0 134.14.2.2 10
end
write memory
```

#### G-DNS

```text
enable
configure terminal
hostname G-DNS
interface GigabitEthernet0/0
 ip address 142.14.1.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 142.14.2.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 8.8.8.1 255.255.255.0
 no shutdown
exit
router ospf 1
 network 142.14.1.0 0.0.0.3 area 0
 network 142.14.2.0 0.0.0.3 area 0
 network 8.8.8.0 0.0.0.255 area 0
exit
end
write memory
```

#### G-WEB

```text
enable
configure terminal
hostname G-WEB
interface GigabitEthernet0/0
 ip address 142.14.1.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 142.250.120.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 142.14.3.2 255.255.255.252
 no shutdown
exit
router ospf 1
 network 142.14.1.0 0.0.0.3 area 0
 network 142.250.120.0 0.0.0.255 area 0
 network 142.14.3.0 0.0.0.3 area 0
exit
end
write memory
```

#### GOOGLE

```text
enable
configure terminal
hostname GOOGLE
interface GigabitEthernet0/0
 ip address 142.14.2.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 142.14.3.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1/0
 ip address 142.14.4.1 255.255.255.252
 no shutdown
exit
router ospf 1
 network 142.14.2.0 0.0.0.3 area 0
 network 142.14.3.0 0.0.0.3 area 0
exit
end
write memory
```

#### BEL-WEB

```text
enable
configure terminal
hostname BEL-WEB
interface GigabitEthernet0/0
 ip address 160.14.1.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 160.14.3.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 178.124.129.1 255.255.255.0
 no shutdown
exit
router ospf 1
 network 160.14.1.0 0.0.0.3 area 0
 network 160.14.3.0 0.0.0.3 area 0
 network 178.124.129.0 0.0.0.255 area 0
exit
end
write memory
```

#### BEL-BY

```text
enable
configure terminal
hostname BEL-BY
interface GigabitEthernet0/0
 ip address 160.14.3.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 160.14.2.2 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 93.85.84.1 255.255.255.0
 no shutdown
exit
router ospf 1
 network 160.14.3.0 0.0.0.3 area 0
 network 160.14.2.0 0.0.0.3 area 0
 network 93.85.84.0 0.0.0.255 area 0
exit
end
write memory
```

#### BEL

```text
enable
configure terminal
hostname BEL
interface GigabitEthernet0/0
 ip address 160.14.1.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1
 ip address 160.14.2.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/0/0
 ip address 170.14.2.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1/0
 ip address 142.14.4.2 255.255.255.252
 no shutdown
exit
router ospf 1
 network 160.14.1.0 0.0.0.3 area 0
 network 160.14.2.0 0.0.0.3 area 0
exit
end
write memory
```

#### MTS

```text
enable
configure terminal
hostname MTS
interface GigabitEthernet0/1
 ip address 217.21.61.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 180.14.1.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/0/0
 ip address 170.14.1.1 255.255.255.252
 no shutdown
exit
interface GigabitEthernet0/1/0
 ip address 170.14.2.2 255.255.255.252
 no shutdown
exit
router ospf 1
 network 217.21.61.0 0.0.0.255 area 0
 network 180.14.1.0 0.0.0.255 area 0
exit
end
write memory
```

#### BORISOV

```text
enable
configure terminal
hostname BORISOV
interface GigabitEthernet0/1
 ip address 172.16.14.1 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 180.14.1.2 255.255.255.0
 no shutdown
exit
router ospf 1
 network 180.14.1.0 0.0.0.255 area 0
exit
end
write memory
```

#### HOME

```text
enable
configure terminal
hostname HOME
interface GigabitEthernet0/1
 ip address 180.14.1.3 255.255.255.0
 no shutdown
exit
interface GigabitEthernet0/2
 ip address 100.65.14.1 255.255.255.252
 no shutdown
exit
router ospf 1
 network 180.14.1.0 0.0.0.255 area 0
exit
end
write memory
```

### Что проверять до BGP

```text
show ip interface brief
show ip ospf neighbor
show ip route ospf
```

Внутри Google пограничный GOOGLE узнаёт сеть DNS 8.8.8.0/24 от G-DNS. Внутри Белтелекома BEL узнаёт сеть Onliner и Kufar от BEL-WEB. На MTS видны два соседа 180.14.1.2 и 180.14.1.3 в состоянии FULL. У разных провайдеров процесс называется `router ospf 1`, но соседства через оптические границы нет. Поэтому для передачи маршрутов между провайдерами нужен [следующий этап](lab14.md).
