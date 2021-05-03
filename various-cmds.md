```
_start.cmd
start valheim_server.exe -nographics -batchmode -name "ValheimGamers" -port 2456 -world "ValheimWorld" -password "password123!" -public 1

_update.cmd
steamcmd.exe +login anonymous +force_install_dir "C:\Server-Games\ValheimServer" +app_update 896660 validate +quit
timeout 5

_open_map_folder.cmd
start C:\Users\Valheim Server Game\AppData\LocalLow\IronGate\Valheim

_open_map_folder_current.cmd
start %userprofile%/AppData/LocalLow/IronGate/Valheim/Worlds


_game_update_service_install.cmd
nssm.exe install "Valheim Game Server Updater" C:\Server-Games\valheimserver\_update.cmd
nssm.exe set "Valheim Game Server Updater" AppDirectory C:\Server-Games\valheimserver
nssm.exe set "Valheim Game Server Updater" AppExit Default Restart
nssm.exe set "Valheim Game Server Updater" DisplayName "Valheim Game Server Updater"
nssm.exe set "Valheim Game Server Updater" ObjectName "NT Service\Valheim Game Server Updater"
nssm.exe set "Valheim Game Server Updater" Start SERVICE_AUTO_START
nssm.exe set "Valheim Game Server Updater" Type SERVICE_WIN32_OWN_PROCESS

_game_service_install.cmd
nssm.exe install "Valheim Game Server" "C:\Server-Games\valheimserver\valheim_server.exe "
nssm.exe set "Valheim Game Server" AppParameters ^"-nographics -batchmode -name ^\^"ValheimGamers^\^" -port 2456 -world ^\^"ValheimWorld^\^" -password ^\^"password123!^\^" -public 1^"
nssm.exe set "Valheim Game Server" AppDirectory C:\Server-Games\valheimserver
nssm.exe set "Valheim Game Server" AppExit Default Restart
nssm.exe set "Valheim Game Server" AppStdout C:\ftp\marvin.redmann\valheim.game.out.log
nssm.exe set "Valheim Game Server" AppStderr C:\ftp\marvin.redmann\valheim.game.error.log
nssm.exe set "Valheim Game Server" AppRotateFiles 1
nssm.exe set "Valheim Game Server" AppRotateOnline 1
nssm.exe set "Valheim Game Server" AppRotateBytes 2097152
nssm.exe set "Valheim Game Server" DisplayName "Valheim Game Server"
nssm.exe set "Valheim Game Server" ObjectName "NT Service\Valheim Game Server"
nssm.exe set "Valheim Game Server" Start SERVICE_AUTO_START
nssm.exe set "Valheim Game Server" Type SERVICE_WIN32_OWN_PROCESS
```