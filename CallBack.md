## CallBack

* [_from, _to, _isRuin] buildingChanged <sup>_Разрушение зданий_</sup>
* [_killed, _killer] entityKilled <sup>_Смерть любого юнита, бот-игрок-техника_</sup>
* [_unit_new, _unit_old] entityRespawned <sup>_Респавн юнита_</sup>
* [_unit, _id, _uid, _name] handleDisconnect <sup>_Дисконнект игрока_</sup>
* [_id, _uid, _name, _jip, _owner] playerConnected <sup>_Присоеденение игрока_</sup>
* [_killed, _killer] playerKilled <sup>_Смерть игрока_</sup>
* [_killed, _killer] vehicleKilled <sup>_Смерть техники_</sup>

***

> * { _YOU_CODE_ } Call SRVCall_fnc_set...
> ***
> 1. { _owner Call SRVRespawn_fnc_connect; } Call SRVCall_fnc_setPlayerConnected;
> 1. { deleteVehicle _killed; } Call SRVCall_fnc_setVehicleKilled;


* SRVCall_fnc_setBuildingChanged Разрушение зданий
* SRVCall_fnc_setEntityKilled Смерть любого юнита, бот-игрок-техника
* SRVCall_fnc_setEntityRespawned Респавн юнита
* SRVCall_fnc_setHandleDisconnect Дисконнект игрока
* SRVCall_fnc_setPlayerConnected Присоеденение игрока
* SRVCall_fnc_setPlayerKilled Смерть игрока
* SRVCall_fnc_setVehicleKilled Смерть техники