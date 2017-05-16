## Как установить SRV на сервер?
Скачайте последнюю версию SRV отсюда [releases](https://github.com/nurbat/A3_Survive/releases)
## Какие модули есть?
* SRVCore - _Находятся все необходимые функции для работы модулей_
* SRVDB - _Плагин, для SQL Запросов_
* SRVRespawn - _Сама система спавна игроков_
* SRVLoot - _Лут менеджер, сортирует и создает вещи в зданиях_
* SRVVehicle - _Система автомобилей на сервере_

## Как настроить файл миссии
1. В файле мисии **description.ext** добавьте в **class Functions**
* > class bis_fnc_execvm { allowedTargets = 0; };
* > class SRVCore_fnc_execCommand { allowedTargets = 2; };
2. Готово
