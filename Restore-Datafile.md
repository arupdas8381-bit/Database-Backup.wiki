# step by step process
## step 1 : Select Database and startup
* $ cat /etc/oratab
* $ . oraenv
* $ ? prod
* $ sqlplus / as sysdba
* SQL> startup;
<img width="1217" height="805" alt="image" src="https://github.com/user-attachments/assets/b3a4d113-ee37-4f3c-8f6e-7bfbc1e382e5" />
<img width="1217" height="805" alt="image" src="https://github.com/user-attachments/assets/153c31c9-c867-4026-bdf7-0fe602ba542a" />
<img width="1110" height="532" alt="image" src="https://github.com/user-attachments/assets/f5100d94-07f0-4900-82ea-b7f66a065e61" />
***

## step 2 : take full backup
* SQL> !rman target/
* RMAN> list backup;
* RMAN> backup database plus archivelog;
<img width="1282" height="392" alt="image" src="https://github.com/user-attachments/assets/917399a6-b372-44c1-b768-ae014d15cba3" />
<img width="1906" height="762" alt="image" src="https://github.com/user-attachments/assets/48786a16-4564-406e-9240-59fbdf2cf29c" />
***

## step 3 : Open datafile
* (2nd terminal)
* SQL> set line 200 pages 200
* SQL> col file_name for a60
* SQL> select file_id,file_name,tablespace_name from dba_data_files;
<img width="1537" height="646" alt="image" src="https://github.com/user-attachments/assets/6f877322-8f37-4b18-bd5a-bbc3b6bb795f" />
***

## step 4 : remove datafiles
* (3rd terminal)
* $ cd /u01/app/oracle/oradata/PROD/
* $ ll
* $ rm *.dbf
<img width="1032" height="531" alt="image" src="https://github.com/user-attachments/assets/bedb039a-ab73-471a-8bb4-a7c5ba12b6f6" />
***

## step 5 : Shutdown database
* (2nd terminal)
* SQL> shut immediate;
* SQL> !ps -ef|grep pmon;
* SQL> shutdown abort;
<img width="1217" height="357" alt="image" src="https://github.com/user-attachments/assets/09d8b18e-bb77-46fb-84a0-5e1c7501b158" />
***

## step 6 : enter into RMAN tool
* SQL> startup
* SQL> !rman target/
<img width="1145" height="616" alt="image" src="https://github.com/user-attachments/assets/abf5946c-3cec-4fa3-9d45-c28b7d743073" />
***

## Step 7 : Restore & recover database
* RMAN> restore database;
* RMAN> recover database;
* RMAN> alter database open;
* RMAN> exit;
<img width="1906" height="537" alt="image" src="https://github.com/user-attachments/assets/4e578f92-1af9-4013-9015-f90d29a28f14" />
<img width="1110" height="535" alt="image" src="https://github.com/user-attachments/assets/2e470f68-67b0-48b8-9b20-f70190df7d24" />
***

