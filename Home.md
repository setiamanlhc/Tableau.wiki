
# Server Configuration and  Administration

## Backup 
Creates a backup of the data managed by Tableau Server. This data includes the Tableau PostgreSQL database (the repository) which contains workbook and user metadata, and extract (.tde or .hyper) files. This data does not include configuration data.


```
tsm  maintenance backup -f <filename>.tsbak -d
```
option:
-f	: to specify file name
-d	: to add timestamp to file

Output location
...\data\tabsvc\files\backups

By default the target location of Tableau backup files are in the Tableau system folder. You can obtain this foler or change the location of the folder.

To get default backup location.
```
tsm configuration get -k basefilepath.backuprestore
```

To change backup location.
```
tsm configuration set -k basefilepath.backuprestore -v "<drive>:\new\directory\path"
```

### Backup Server Setting
Another backup you shall do is the server setting. This is important in case of the server has uninteneded changes, you can troubleshoot and reverse back by having this backup.

```
tsm settings export -f <filename>.json
```

### Backup Log

```
tsm maintenance ziplogs -f <FileName> -d
```
option:
-f	: to specify file name
-d	: to add timestamp to file

To get default ziplog location.
```
tsm configuration get -k basefilepath.log_archive
```

Change Ziplog location
```
tsm configuration set -k basefilepath.log_archive -v "<drive>:\new\directory\path"
```

## Enable Offline Map

To enable portal to display offline map, the offline map shall be copied over to the server on the following folder:

…Tableau Server\packages\vizsqlserver<version>\local\maps\US\normal

For Desktop it should be in the following folder:

C:\Program Files\Tableau\<Version>\Local\Maps\US\normal

## Disable or Enable SSO using SSPI
The following command will disable SSO using AD. The changes will take effect only after restart the server. This authentication use SSPI. 
https://help.tableau.com/current/server/en-us/cli_authentication_tsm.htm#TSMSspi

Enable
tsm authentication sspi enable 
tsm pending-changes apply

Disable
tsm authentication sspi disable 
tsm pending-changes apply


# Resource

## Tsm maintenance
https://help.tableau.com/current/server/en-us/cli_maintenance_tsm.htm

## Internal Tables
https://github.com/isajediknight/Tableau-Server-Postgres-Queries  

