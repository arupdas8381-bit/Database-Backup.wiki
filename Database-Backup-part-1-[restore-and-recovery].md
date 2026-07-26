# Physical Hot Backup
### 1. Database up/running check
<img width="1062" height="251" alt="image" src="https://github.com/user-attachments/assets/0f072074-50d9-47ad-9992-0ebb9b58209c" />
***

### 2. Archive mode check
#### for physical backup archive mode should be enabled.
#### command -
          * sql> select name, open_mode, log_mode from v$database;
          * sql> archive log list;
<img width="935" height="386" alt="image" src="https://github.com/user-attachments/assets/6fc28e17-2429-4fa1-8497-f25704f438b5" />
***

### 3. steps to bring LOG mode no-archive to archive.
#### command -
               * sql> shut immediate;
               * sql> startup mount;
               * sql> alter database archivelog;
               * sql> alter database open;
               * sql> archive log list;
<img width="882" height="572" alt="image" src="https://github.com/user-attachments/assets/7964df70-18ca-4529-b2ed-17c8de0e630c" />
<img width="1005" height="410" alt="image" src="https://github.com/user-attachments/assets/7094e893-d118-45b4-bb75-35d300f56768" />
***

### 4. To check fast_recovery_area.
#### Command-
             * show parameter reco;
<img width="1232" height="307" alt="image" src="https://github.com/user-attachments/assets/2eaacb44-1d68-4c86-92d6-4fae6c2febb0" />
***

### 5. Process to take back up step by step:
### For backup we need a tool called 'RMAN'
#### To enter 'RMAN' command-
                             * !rman target/
                             * or
                             * rman
                             * connect target
<img width="1290" height="312" alt="image" src="https://github.com/user-attachments/assets/186ef157-50b4-4e5f-a297-6ec100bb5fa5" />
<img width="1181" height="395" alt="image" src="https://github.com/user-attachments/assets/fec617a4-29c2-4371-a5d8-d268b7902750" />
***

### Take full backup from 'RMAN'
#### command- 
             * RMAN> backup database plus archivelog; 
<img width="1911" height="657" alt="image" src="https://github.com/user-attachments/assets/d4396cf9-fd04-41e4-a5ab-cc8a019ef51a" />
<img width="1912" height="847" alt="image" src="https://github.com/user-attachments/assets/f4269e9f-0fed-42b9-bdba-42b3ce6142aa" />
***

### To check if any backup happened or not
#### command- 
              * RMAN> list backup;
<img width="1917" height="811" alt="image" src="https://github.com/user-attachments/assets/39c7b9a0-4b33-4ebd-8c7a-3df7fbd44a6c" />
<img width="1911" height="807" alt="image" src="https://github.com/user-attachments/assets/ef2971bf-ca1d-4444-ba49-6b053490cee2" />
***

### Also you can check through the directry
#### command- 
             * $ cd /u01/app/oracle/fast_recovery_area/PROD
             * $ ll
             * $ cd autobackup
             * or
             * $ cd backupset
<img width="1170" height="615" alt="image" src="https://github.com/user-attachments/assets/ec4f787d-2c53-4753-9335-a186c4dbb843" />
***

### 6. Clear Backup
#### command- 
             * RMAN> delete backup;
<img width="1906" height="472" alt="image" src="https://github.com/user-attachments/assets/3b50365b-f878-4010-9326-1cd35dadd627" />
<img width="1906" height="537" alt="image" src="https://github.com/user-attachments/assets/9353b4d5-9d4c-4f6b-bfbc-4c36dba293b4" />

