# 2. Recover Control file
## step by step process
### step 1 : Select Database and startup
* $ cat /etc/oratab
* $ . oraenv
* $ ? prod
* $ sqlplus / as sysdba
* SQL> startup;
<img width="1217" height="805" alt="image" src="https://github.com/user-attachments/assets/e1b47d0c-7d32-44d6-a254-7e58aa580068" />
 <img width="1110" height="532" alt="image" src="https://github.com/user-attachments/assets/2d759441-864c-4e5c-957e-3d41e9e46406" />
***

## step 2 : Check archive mode & check backup location
* SQL> archive log list; (it should be in enable mode)
* SQL> show parameter reco;
* $ cd /u01/app/oracle/fast_recovery_area/ (switch terminal)
* $ ll
* $ cd PROD/
* $ ll
* $ cd (if any backup happened early then autobackup and backupset directory will be there)
<img width="845" height="225" alt="image" src="https://github.com/user-attachments/assets/29b5d44e-d2db-4691-aed4-132a07b12fb1" />
<img width="1240" height="332" alt="image" src="https://github.com/user-attachments/assets/26db49e0-1991-4a6e-ac6e-81f8b5228e22" />
<img width="1072" height="460" alt="image" src="https://github.com/user-attachments/assets/5239ed45-c40b-482a-9bbd-49fe489a7a83" />
***
## step 3 : take full backup
* SQL> !rman target/
* RMAN> list backup;
* RMAN> backup database plus archivelog;
<img width="1282" height="392" alt="image" src="https://github.com/user-attachments/assets/27b9b348-318f-4761-82d9-6cbb564ce41f" />
<img width="1906" height="762" alt="image" src="https://github.com/user-attachments/assets/88c180db-009c-49dd-9832-d000e60190dc" />
***

## step 4 : Database shutdown and and remove controlfile
* (in 1st terminal)
* . oraenv
* ? prod
* $ sqlplus / as sysdba
* SQL> shut immediate;
* (in 2nd terminal)
* $ cd /u01/app/oracle/oradata
* $ ll
* $ cd PROD/
* $ ll
* $ rm control01.ctl
<img width="1197" height="612" alt="image" src="https://github.com/user-attachments/assets/eddbbee2-c595-491c-959b-ec774f5b2326" />
<img width="1142" height="622" alt="image" src="https://github.com/user-attachments/assets/90c5c378-bd32-47f0-86da-9a19f095f5c9" />
***

## Step 5 : Enter RMAN & startup from rman
* SQL> !rman target/
* RMAN> startup nomount;
<img width="1202" height="812" alt="image" src="https://github.com/user-attachments/assets/b3d4292c-bedb-4889-92e7-1fc02a640bd9" />
***

## Step 6 : Restore Control file
* restore spfile from '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_07_29/o1_mf_s_1239865248_o6loy8j2_.bkp';
<img width="1762" height="342" alt="image" src="https://github.com/user-attachments/assets/d16ddc56-008f-4920-ba57-27dea29e5622" />
***

## Step 7 : Restore Database
* RMAN> alter database mount;
* RMAN> restore database;
<img width="1511" height="776" alt="image" src="https://github.com/user-attachments/assets/952893fb-8b8b-4605-96c4-19a3deac8b39" />
***

## Step 7 : Recover Database
* RMAN> recover database;
* RMAN> alter database open resetlogs;
<img width="1919" height="550" alt="image" src="https://github.com/user-attachments/assets/feb15c8c-f276-4c13-911b-c7f5b4d8b226" />
***

## Step 8 : Exit and check current log and scn
* RMAN> exit
* SQL> conn / as sysdba;
* SQL> archive log list;
* SQL> select current_scn from v$database;
* ( The archive log number will reset but scn number will increase this is called database incarnation )
<img width="1487" height="712" alt="image" src="https://github.com/user-attachments/assets/1c6ee45d-6eaa-4467-b345-e8e09c9f6026" />
