[$param, ${ CODE }, $Client] Call SRVCore_fnc_execCommand;
* > [player, { diag_log format["%1 is Called", _this]; }] Call SRVCore_fnc_execCommand; //Выполняет команду на сервере, с клиента
* > [player, { diag_log format["%1 is Called", _this]; }] Call remoteExec ["SRVCore_fnc_execCommand", 2]; //Выполняет команду на сервере, с клиента
* > [_message, { player commandChat _this; }, _player] Call SRVCore_fnc_execCommand; //Выполняет команду на клиенте, со сервера

**$Key** = [$time, ${ CODE }, $isGlobalTime = false] Call SRVCore_fnc_createJob;
* > [60, { diag_log "60 Seconds Later"; }] Call SRVCore_fnc_createJob; //Выполнит задачу через 60 секунд
* > [time + 120, { diag_log "60 Seconds Later"; }, true] Call SRVCore_fnc_createJob; //Выполнит задачу через 120 секунд, относительно времени сервера

[$key] Call SRVCore_fnc_deleteJob;
* > "0000-KEY1" Call SRVCore_fnc_deleteJob; //Удаляет созданную задачу, по ключу

[$nameEvent, ${ CODE }] Call SRVCore_fnc_createEvent;
see [One](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers), [Two](https://community.bistudio.com/wiki/Arma_3:_Event_Handlers/addMissionEventHandler)
* > ["PlayerConnected", { diag_log "Player is Connected"; }] Call SRVCore_fnc_createEvent; //Создает новый ивент

**$IdValue** = [$KEY <STRING, OBJECT>, $varKey <STRING>, $varValue] Call SRVCore_fnc_setVar;
* > [_player getVariable ["Session", ""], "Money", 50] Call SRVCore_fnc_setVar; //Создает новую запись в сессии игрока

**$Value** = [$KEY <STRING, OBJECT>, $varKey <STRING> ] Call SRVCore_fnc_getVar;
* > [_player getVariable ["Session", ""], "Money"] Call SRVCore_fnc_getVar; //Достает запись из сессии игрока