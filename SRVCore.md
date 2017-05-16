[$param, ${ CODE }, $Client] Call SRVCore_fnc_execCommand;
* > [player, { diag_log format["%1 is Called", _this]; }] remoteExec ["SRVCore_fnc_execCommand, 2]; //Выполняет команду на сервере, с клиента
* > [_message, { player commandChat _this; }, _player] Call SRVCore_fnc_execCommand; //Выполняет команду на клиенте, со сервера

