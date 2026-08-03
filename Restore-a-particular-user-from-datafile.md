# step by step process
## step 1 : Select Database and startup
* $ cat /etc/oratab
* $ . oraenv
* $ ? prod
* $ sqlplus / as sysdba
* SQL> startup;
<img width="1217" height="805" alt="image" src="https://github.com/user-attachments/assets/f8b93510-1d35-4b2a-aee4-74656cfccdad" />
<img width="1217" height="805" alt="image" src="https://github.com/user-attachments/assets/7aaeac10-d0fc-4413-8fbc-d5a832c2b4e2" />
<img width="1110" height="532" alt="image" src="https://github.com/user-attachments/assets/6cea5564-80f9-4d1c-b13c-083a3bfb1514" />
***

## step 2 : take full backup
* SQL> !rman target/
* RMAN> list backup;
* RMAN> backup database plus archivelog;
<img width="1282" height="392" alt="image" src="https://github.com/user-attachments/assets/27cd7bbf-71db-4230-b7c1-97cf16ad0fc2" />
<img width="1906" height="762" alt="image" src="https://github.com/user-attachments/assets/75fc1ae3-32a1-4ceb-9773-4ea6d1ec7de8" />
***

## step 3 : Open datafile
* (2nd terminal)
* SQL> set line 200 pages 200
* SQL> col file_name for a60
* SQL> select file_id,file_name,tablespace_name from dba_data_files;
<img width="1537" height="646" alt="image" src="https://github.com/user-attachments/assets/61b23bd5-33a5-48c2-84ca-d3f0efd71f38" />


