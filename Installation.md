## Как установить SRV на сервер?
Скачайте последнюю версию SRV отсюда [releases](https://github.com/nurbat/A3_Survive/releases)
## Какие модули есть?
* SRVCore - _Находятся все необходимые функции для работы модулей_
* SRVDB - _Плагин, для SQL Запросов_
* SRVCall - _Система ивентов, необходим для независимой работы модулей_
* SRVRespawn - _Сама система спавна игроков_
* SRVLoot - _Лут менеджер, сортирует и создает вещи в зданиях_
* SRVVehicle - _Система автомобилей на сервере_

## Как настроить файл миссии
1. Перейти в папку с миссией **SRV.Altis** и скопировать папку **SRV**
2. Вставить **SRV** в свою папку с миссией
3. В файле **init.sqf** добавьте строку 
* > execVM "SRV\loadModules.sqf";
4. В файле **description.ext** добавьте в **class Functions**
* > class bis_fnc_execvm { allowedTargets = 0; };
* > class srvcore_fnc_execClient { allowedTargets = 2; };
5. Готово
