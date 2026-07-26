# Physical Hot Backup
### 1. Database up/running check
<img width="1062" height="251" alt="image" src="https://github.com/user-attachments/assets/0f072074-50d9-47ad-9992-0ebb9b58209c" />
***

### 2. Archive mode check
#### for physical backup archive mode should be enabled.
#### command -
          * sql> select log_mode from v$database;
          * sql> archive log list;
<img width="1271" height="785" alt="image" src="https://github.com/user-attachments/assets/74fb3cf5-7328-4a50-bbb6-c944d55061f1" />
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

