## Как установить SRV на сервер?
Скачайте последнюю версию SRV отсюда [releases](https://github.com/nurbat/A3_Survive/releases)
## Установка файлов.
Распакуйте файлы во временную папку.


## Как настроить файл миссии
1. Перейти в папку с миссией **SRV.Altis** и скопировать папку **SRV**
2. Вставить **SRV** в свою папку с миссией
3. В файле **init.sqf** добавьте строку **execVM "SRV\loadModules.sqf";**
4. В файле **description.ext** добавьте в **class Functions**
* > class bis_fnc_execvm { allowedTargets = 0; };
* > class srvcore_fnc_execClient { allowedTargets = 2; };
5. Готово
