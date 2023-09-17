The configuration of FTP backups can be a bit tricky. The following illustrates a way to make it work.

First create an FTP account. I use cPanel in my host to do this. IMPORTANT: notice that, while cPanel added a Directory to my account (that is, tenutoweb.com/myftp) that path is **invisible** to my ftp account once I'm logged in the FTP server. See the Backdrop configuration below for this.
 
<img width="772" alt="Screen Shot 2023-09-17 at 8 09 31 AM" src="https://github.com/backdrop-contrib/backup_migrate/assets/9938978/a9f82e5b-bb6f-49e2-aed8-7b9688f92f0a">
 
Once I have that, I configure Backup and Migrate. I added a new FTP destination:

<img width="758" alt="Screen Shot 2023-09-17 at 8 40 00 AM" src="https://github.com/backdrop-contrib/backup_migrate/assets/9938978/732250f5-5b7c-4359-83bd-3e9b86991c2c">

A very important point: I put `/` in the path, NOT the full path. This is the **relative** path for my ftp user once it's logged in. IF you want to put files within a sub-folder, then you **must** create that sub-folder by logging in using an FTP client program, and creating a subfolder. 

I then create a backup. Just to make sure that the backup worked, I go to Settings and click "List Files"

<img width="1179" alt="Screen Shot 2023-09-17 at 8 46 35 AM" src="https://github.com/backdrop-contrib/backup_migrate/assets/9938978/3744ce32-c914-4934-8cde-f76d826373a6">

And I can see the file of the last (and only) backup in my account:
<img width="1238" alt="Screen Shot 2023-09-17 at 8 46 52 AM" src="https://github.com/backdrop-contrib/backup_migrate/assets/9938978/47cc27cb-e9e9-4cc1-b4d1-9e7002373a0c">


## Additional comments by a user with issues with the above FTP configuration

The module still can't access the top level with the path "/" (it's different for each provider) but with e.g. "/httpdocs" or the subdirectory "/httpdocs/myfolder" Backup and Migrate works fine now in the exchange via FTP.

PS: With my provider (not all of them) you have to use passive mode for FTP, so check the box "Use PASV transfers" (just below the "Password" field).
