### XenForo 2.1 (Step 1)
- Configure the [whitelist.php](https://github.com/Get-Your-Path/GetYourPath_ArmA3_Whitelisting-System/blob/main/whitelist.php) with your database information (Line 23,24,25,26 and 34,35,36,37)
- Configure the [whitelist.php](https://github.com/Get-Your-Path/GetYourPath_ArmA3_Whitelisting-System/blob/main/whitelist.php) with your XenForo 2.1 group information (line 62). You can add as many groups / secondary groups as you want. Respect the syntax already present.
- Upload the [whitelist.php](https://github.com/Get-Your-Path/GetYourPath_ArmA3_Whitelisting-System/blob/main/whitelist.php) on your Website.
- Create a CRON job that will automatically run https://yourserver.com/whitelist.php every 15 minutes (recommended).

### Database (Step 2)
- Execute the script [database](https://github.com/Get-Your-Path/GetYourPath_ArmA3_Whitelisting-System/blob/main/database.sql) in the database of your **Gameserver**.
```
uid = Player SteamID64
beguid = Player BattlEye UID
forumid = XenForo 2.1 player id
```

### Batch (Step 3)
- Put the [App folder](https://github.com/Get-Your-Path/GetYourPath_ArmA3_Whitelisting-System/tree/main/App) on your Dedicated Server.
- Configure [StartWhitelist.bat](https://github.com/Get-Your-Path/GetYourPath_ArmA3_Whitelisting-System/blob/main/App/StartWhitelist.bat) with your RCON information.
- Start [StartWhitelist.bat](https://github.com/Get-Your-Path/GetYourPath_ArmA3_Whitelisting-System/blob/main/App/StartWhitelist.bat) after each start of your server.