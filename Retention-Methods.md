# File Sharing Modes  

#### Permanent Sharing  
- Files are stored indefinitely in a specified directory.  
- Suitable for scenarios where long-term access to uploaded files is required.  
⚠️ **Not wise for PAS/IMPACT Systems, works best only for internal**. 

#### Temporary Sharing  
- Files are stored temporarily and require scheduled cleanup tasks.  
- Example: Use a cron job to execute cleanup scripts like `clean.php`:  
```bash
php clean.php
```  

*Runs every day at midnight*.
```bash
0 0 * * * /usr/bin/php /srv/mount/cleanup.php
```