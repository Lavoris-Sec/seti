# ЛР 3. Коммутация, ARP, консоль и Port Security

**Что изучаем:** как два ПК в одной подсети находят друг друга и как коммутатор решает, через какой порт передать кадр. ARP помогает ПК узнать MAC по IPv4. Port Security ограничивает число MAC, которые порт может принять как разрешённые.

Чтобы открыть консоль, нажмите на значок коммутатора и выберите **CLI**. На ПК используйте **Desktop → Command Prompt**. Консоль коммутатора и командная строка ПК используют разные команды. Например, `show mac address-table` вводится на коммутаторе, а `arp -a` - на ПК.

Источник практики - `lab3.pkt`. Методичка - `switching arp console l2 security.docx`.

## Что нужно знать перед работой

| Понятие | Что нужно понять в этой работе |
| --- | --- |
| Кадр и MAC-адрес | Кадр Ethernet несёт данные по локальной сети. В нём есть MAC отправителя и MAC получателя. Коммутатор учится по первому и выбирает выходной порт по второму |
| IP-адрес и маска | Маска показывает, в какой подсети находится узел. У PC10 и PC11 маска `/24`, поэтому адреса `192.168.10.10` и `192.168.10.20` относятся к одной подсети |
| ARP | ПК узнаёт MAC по локальному IP. Для соседнего ПК он ищет MAC этого ПК, для удалённого IP ищет MAC шлюза |
| ICMP и ping | `ping` проверяет, доходит ли ICMP-запрос и возвращается ли ответ. ARP может понадобиться перед первым запросом |
| Port Security | Правило на конкретном порту. В этом проекте порт принимает до двух разрешённых MAC, а `protect` отбрасывает кадры от лишнего источника |

Держите в голове две таблицы. `arp -a` на PC10 отвечает на вопрос «какой MAC у `192.168.10.20`?». `show mac address-table` на Switch2 отвечает на вопрос «за каким портом находится этот MAC во VLAN 10?». Если запись ARP уже есть, ПК может сразу отправить ICMP. Если запись в таблице коммутатора успела устареть, первый кадр с неизвестным MAC назначения будет разослан через подходящие порты той же VLAN.

В IOS приглашение `Switch>` означает обычный режим просмотра, `Switch#` - привилегированный режим после `enable`, `Switch(config-if)#` - настройки выбранного интерфейса. Перед настройкой Port Security проверьте, что выбрали именно порт ПК. В этой схеме на Switch2 это Fa0/2 или Fa0/3.

## Команды Cisco Packet Tracer

### Осмотр схемы и таблиц

В CLI коммутатора нажмите Enter. В привилегированном режиме выполните:

```text
enable
show running-config
show startup-config
show interfaces status
show vlan brief
show interfaces trunk
show mac address-table
show mac address-table dynamic
show mac address-table interface fastEthernet0/2
```

На Multilayer Switch0 используйте `show ip interface brief`, `show ip route` и `show ip arp`. На PC10 откройте **Desktop → Command Prompt**:

```text
ipconfig /all
arp -a
ping 192.168.10.20
arp -a
```

В **Simulation** оставьте ARP и ICMP, отправьте **Add Simple PDU** с PC10 на PC11 и нажимайте **Capture/Forward**. Сравните ARP-кэш ПК и таблицу MAC коммутатора до обмена и после него. В **Realtime** повторите ping по другим адресам из таблицы ниже.

### Топология и настройка access-портов

На каждом L2-коммутаторе в проекте порты Fa0/2-3 подключены к ПК. Блок ниже воспроизводит их общие параметры. VLAN 10 должна существовать локально.

```text
enable
configure terminal
vlan 10
exit
interface range fastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 10
 switchport port-security
 switchport port-security maximum 2
 switchport port-security violation protect
exit
interface gigabitEthernet0/2
 switchport mode trunk
end
show port-security
show port-security address
show port-security interface fastEthernet0/2
show port-security interface fastEthernet0/3
```

В режиме интерфейса `switchport port-security ?` показывает доступные параметры (`aging`, `mac-address`, `maximum`, `violation`), а `switchport port-security violation ?` - поддерживаемые режимы. `exit` дважды возвращает из режима интерфейса в EXEC. Команда `end` возвращает туда сразу.

На Multilayer Switch0 реальные uplink - Gi1/0/22-24. Далее основные настройки из сохранения:

```text
enable
configure terminal
vlan 10
 name blue
exit
vlan 20
 name pink
exit
vlan 30
 name green
exit
interface range gigabitEthernet1/0/22 - 24
 switchport mode trunk
exit
interface vlan 10
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
interface vlan 20
 ip address 192.168.20.1 255.255.255.0
 no shutdown
exit
interface vlan 30
 ip address 192.168.30.1 255.255.255.0
 no shutdown
exit
ip routing
end
show vlan brief
show interfaces trunk
show ip interface brief
```

На ПК задайте статический адрес через **Desktop → IP Configuration**. Команда `copy running-config startup-config` выполняется из привилегированного режима (`Switch#`) и сохраняет настройки в NVRAM. Сохранение самого проекта выполняется отдельно через **File → Save**.

### Учебный пример со строгой привязкой MAC

В отдельной копии выберите свободный access-порт и подставьте MAC своего тестового ПК вместо `aaaa.bbbb.cccc`. `interface fastEthernet0/1` ниже соответствует примеру из методички. В `lab3.pkt` на Switch2 и Switch4 этот порт уже задан как trunk, поэтому для примера нужен отдельный стенд или свободный порт.

```text
enable
configure terminal
interface fastEthernet0/1
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address aaaa.bbbb.cccc
 switchport port-security violation shutdown
end
show port-security interface fastEthernet0/1
show interfaces status
```

Для сравнения режимов в конфигурации интерфейса задают `switchport port-security violation restrict` или `switchport port-security violation protect`. Если порт оказался в `err-disabled`, после устранения причины выполните `shutdown` и `no shutdown` в режиме данного интерфейса. В сохранении обнаружен режим `protect` с лимитом 2 на шести клиентских портах. Статических `switchport port-security mac-address` на них нет.

## Теория и результаты сверки

### Один обмен кадрами по шагам

PC10 с адресом `192.168.10.10/24` и PC11 с `192.168.10.20/24` подключены к Switch2 через Fa0/2 и Fa0/3. Маска `/24` даёт обоим сеть `192.168.10.0`. Поэтому PC10 ищет MAC PC11 напрямую. Адрес шлюза понадобится только для связи с другой подсетью.

1. PC10 отправляет широковещательный ARP Request, если MAC PC11 пока неизвестен. Switch2 запоминает MAC **отправителя** на Fa0/2 и передаёт запрос через остальные подходящие порты VLAN 10.
2. PC11 отвечает своим MAC. Коммутатор узнаёт адрес PC11 на Fa0/3. После этого у PC10 есть IP и MAC назначения, а у коммутатора - порт, куда переслать кадр.
3. PC10 отправляет ICMP Echo Request. PC11 отвечает ICMP Echo Reply. При повторном ping записи могут уже существовать, поэтому ARP может не появиться. В режиме **Simulation** `Capture/Forward` помогает наблюдать обмен по одному событию.

`show mac address-table` читается по колонкам **Vlan**, **Mac Address**, **Type**, **Ports**. Запись `DYNAMIC` означает, что адрес выучен по входящему кадру. Пустая таблица сразу после запуска возможна, пока устройства ещё не обменялись кадрами. Сравните её до и после ping. В `arp -a` на PC10 вы увидите сопоставление `192.168.10.20` → MAC PC11, если обмен успешно состоялся.

### Зачем ограничивать MAC на пользовательском порту

На обычном порту заранее известно, сколько подключений ожидается. `switchport port-security maximum 2` оставляет место для двух разрешённых MAC. Например, за одним портом могут быть ПК и IP-телефон. Счётчик доступных адресов - это ограничение для порта, а не количество ПК во всей VLAN. В лабораторном режиме `protect` кадры от лишнего источника отбрасываются, а порт остаётся рабочим для разрешённых адресов. Поэтому зелёный линк сам по себе ещё не подтверждает, что кадр прошёл.

В выводе `show port-security interface fastEthernet0/2` сравнивайте **Port Status**, **Violation Mode**, **Maximum MAC Addresses**, **Total MAC Addresses**. Режим `shutdown` при нарушении может перевести порт в `err-disabled`. После устранения причины интерфейс возвращают в рабочее состояние. `show running-config` отвечает на вопрос, что настроено сейчас, а `show startup-config` - что будет загружено из NVRAM после перезапуска.

**Самопроверка.** Почему `show mac address-table` не показывает IP PC11? Коммутатор L2 пересылает кадры по MAC и VLAN. IP и MAC соседа сопоставляет ARP-кэш ПК. Почему для PC6 может работать локальный ping при неверном шлюзе? Узлы той же `/24` получают кадры напрямую, проблемный шлюз проявляется при обращении за пределы подсети.

Уровень L2 пересылает Ethernet-кадры по таблице MAC, уровень L3 маршрутизирует IP-пакеты между сетями. Коммутатор узнаёт **MAC источника** и входной порт, а решение о пересылке принимает по **MAC назначения**. На `show mac address-table` видно, в какой VLAN и за каким портом выучен MAC. Неизвестный unicast и broadcast рассылаются через подходящие порты той же VLAN.

ARP связывает локальный IPv4 следующего узла с его MAC. После `ping 192.168.10.20` PC10 может увидеть MAC PC11 в `arp -a` при успешном обмене. Для удалённой сети ПК ищет MAC шлюза. ARP-кэш ПК отображает IP → MAC, таблица коммутатора - VLAN и MAC → порт.

`switchport port-security maximum 2` задаёт лимит MAC. `protect` отбрасывает кадры с нарушением, `restrict` также отражает нарушение в счётчике и может уведомлять, `shutdown` переводит интерфейс в `err-disabled`. `show port-security interface fastEthernet0/2` помогает отличить настроенный максимум от числа фактически выученных адресов. [Общая теория](theory.md#switching)

| L2-коммутатор | Fa0/2 | Fa0/3 | Gi0/2 → Multilayer Switch0 |
| --- | --- | --- | --- |
| Switch2 | PC10, `192.168.10.10` | PC11, `192.168.10.20` | Gi1/0/24 |
| Switch3 | PC9, `192.168.10.30` | PC8, `192.168.10.40` | Gi1/0/23 |
| Switch4 | PC7, `192.168.10.50` | PC6, `192.168.10.60` | Gi1/0/22 |

У шести ПК маска `/24`, access VLAN 10. У PC6 настроен шлюз `192.168.10.3`, у остальных `192.168.10.1`. В схеме SVI VLAN 10 имеет адрес `.1`, поэтому PC6 выделен для проверки маршрутизации за пределы подсети. Названия Switch2-4 относятся к подписям на схеме. В IOS у всех четырёх коммутаторов сохранён hostname `Switch`. В проекте есть `startup-config` для каждого из них. Fa0/1 всех трёх L2 свободны по таблице кабелей. На Switch2 и Switch4 там сохранён режим trunk, на Switch3 - access VLAN 10. На Switch3 в базе есть также VLAN 20, на Switch4 - VLAN 30, клиентских подключений в этих VLAN в схеме нет.

Сохранение подтверждает VLAN 10, статическую адресацию, uplink и настройки защиты. Сравнение таблиц до и после ICMP и срабатывание защиты в демонстрации требуют отдельной проверки. Следующий проект с адресами `10.14.X.0/24` описан в [ЛР 4](lab4.md).
