# 2lbms -  second life battery management system for used car batteries.

## What is needed? brainstorming

Read first - to get the right mind set (German): [bfe.admin.ch](http://www.bfe.admin.ch/php/modules/publikationen/stream.php?extlang=de&name=de_512886920.pdf&usg=AOvVaw1JI_7GOP2WQnTsSbrSDFgh)

We want to reduce the cost for the BMS or have a bigger System.

Current project idea is to have the 2lbms for a public outdoor swimming pool open in summertimes. Solar panels generating the power, Swimming pool uses this power, batteries needed for overnight in summertime and over month in winter. Summer duration / swimmingpool open 4.5 month - power for about 60 households needed - and in winter swimmingpool close for 7.5 month - power for about 3 households needed.
Battery size: 150 kWh up to 1.5 MWh

[Auswertung von 4 Tag/Nacht Zyklen](https://github.com/hitch1701/2lbms/blob/master/Auswertungsergebnis.pdf)

[Auswertung von 7 Jahrszyklen (Excel xlsx) - nur letze drei nach Umbau relevant](https://github.com/hitch1701/2lbms/blob/master/Zaehlerstand-Badi.xlsx)

[Preise EKZ 2018](https://github.com/hitch1701/2lbms/blob/master/Elektrizitätstarife-Geschaeftskunden-2018-EKZ.pdf)

### Entities: 
Battery, battery cluster, battery system, inverter, sensors, cooling/heating systems charging system, supplying system Solarpanels around 200 kWp, software, hardware, technical surrounding, contract, regulations.

See also [Interfaces](https://github.com/hitch1701/2lbms/wiki/Interfaces)

### Battery: 
capacity, profile, type, age, cycle Limits: low, high Temperature: best, high, low Status: Failure, charging, supplying, temperatur off, charge off

### Sensor: 
Temperature, Humidity, Liquid, Motion, Smoke, Weather forecast, Time

Inverter, battery, cluster, charging system, suppling system Current: min, max, best Voltage: min, max, best

### Wrong goings from other projects: 
* deep deloading due to snow, 
* battery cell replacement takes took longer than expected, 
* a malfunction with the battery control program and temporary communication errors with the battery control system, 
* communication lags required load curtailment

Standarts:OpenADR

### Pick-up words, surrounding ongoing: 
see also [Interfaces](https://github.com/hitch1701/2lbms/wiki/Glossary)

[batteryuniversity.com](http://batteryuniversity.com/learn/article/bu_003_dedication )

[ekz grossbatterie](https://www.ekz.ch/blue/de/innovation/2017/megabatterie.html)

[greentechmedia.com](https://www.greentechmedia.com/articles/read/bmw-and-pge-prove-electric-vehicles-can-be-a-valuable-grid-resource#gs.nJT9etQ )

Olivine scheduling, CAISO, "i ChargeForward"- BMW OASIS, 

UCA, NAESB (North American Energy Standards Board), 

ASHRAE (American Society of Heating, Refrigeration, and Air‐Conditioning Engineers).