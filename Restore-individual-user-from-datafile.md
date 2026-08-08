# step by step process
## step 1 : Select Database and startup
* $ cat /etc/oratab
* $ . oraenv
* $ ? prod
* $ sqlplus / as sysdba
* SQL> startup;
<img width="1217" height="805" alt="image" src="https://github.com/user-attachments/assets/0e18623f-2abf-4392-91aa-f12457ab3208" />
<img width="1217" height="805" alt="image" src="https://github.com/user-attachments/assets/67774ca9-59c9-4547-ace3-a639d01f316d" />
<img width="1110" height="532" alt="image" src="https://github.com/user-attachments/assets/9a3cffa9-04be-4d52-b60b-de123a256887" />
***

## step 2 : Open datafile name and create a user
* (2nd terminal)
* SQL> select name from v$datafile;
* SQL> SQL> create user arup identified by oracle default tablespace users quota 1g on users;
* SQL> grant create session, create table to arup;
<img width="1682" height="645" alt="image" src="https://github.com/user-attachments/assets/626f9ecb-f8ae-407c-be21-74c2eade7bc9" />
***

## Step 3 : Login with user "arup" and create table
* (3rd terminal)
* $ . oraenv
* $ ? prod
* $ sqlplus [user]/[password]
* SQL> show user;
* SQL> create table t1(id number);
* SQL> insert into t1 values(1);
* SQL> /
* SQL> commit;
<img width="1407" height="770" alt="image" src="https://github.com/user-attachments/assets/81d5d834-a42f-4cf2-9a1a-d52b1961a7a2" />
<img width="1005" height="781" alt="image" src="https://github.com/user-attachments/assets/47204848-209c-466d-9119-b107dea6eae0" />
***

## step 4 : take full backup
* SQL> !rman target/
* RMAN> list backup;
* RMAN> backup database plus archivelog;
<img width="1282" height="392" alt="image" src="https://github.com/user-attachments/assets/9e46c3b7-e4e6-46a3-9051-468a2b8cb1c6" />
<img width="1906" height="762" alt="image" src="https://github.com/user-attachments/assets/648167b1-fbc7-4359-81c0-5887c0300e12" />
***

## step 5 : remove user datafile physically
* (4th terminal)
* $ cd /u01/app/oracle/oradata/PROD/
* $ ll
* $ rm users01.dbf
* $ ll
<img width="1097" height="652" alt="image" src="https://github.com/user-attachments/assets/0f41c75c-2953-4114-9392-34cb795f4872" />
***

## step 6 : clear user datafile from buffer cache
* (3rd terminal)
* SQL> conn / as sysdba;
* SQL> grant alter system to arup;
* SQL> conn arup/oracle;
* SQL> select * from t1;
* SQL> alter system flush buffer_cache;
* SQL> alter system flush buffer_cache global;
* SQL> alter system flush shared_pool;
<img width="952" height="672" alt="image" src="https://github.com/user-attachments/assets/8d410816-9490-4f74-8d71-98c33dbdfec3" />
<img width="780" height="336" alt="image" src="https://github.com/user-attachments/assets/c9dc0b35-be8d-40b3-aff3-bae81d12714d" />
***

## step 7 : restore and recover user datafile (part 1)
(another terminal)
SQL> conn [user]/[password]
SQL> select * from t1;
**copy '/u01/app/oracle/oradata/PROD/users01.dbf'**
<img width="1230" height="326" alt="image" src="https://github.com/user-attachments/assets/1233c5e9-14f1-486f-8878-4c0cb43eff1d" />
***

## step 8 : restore and recover user datafile (part 2)
* (3rd terminal)
* SQL> conn / as sysdba
* SQL> alter database datafile '/u01/app/oracle/oradata/PROD/users01.dbf' offline;
* SQL> !rman target/
* RMAN> restore datafile '/u01/app/oracle/oradata/PROD/users01.dbf';
* RMAN> recover datafile '/u01/app/oracle/oradata/PROD/users01.dbf';
* RMAN> exit
* SQL> alter database datafile '/u01/app/oracle/oradata/PROD/users01.dbf' online;
<img width="1917" height="772" alt="image" src="https://github.com/user-attachments/assets/f224d346-1a87-4049-b65f-d800667ff715" />
<img width="1360" height="532" alt="image" src="https://github.com/user-attachments/assets/52086e85-2c5f-441b-927f-680a139568c8" />
***

## final step : check if user datafile restored 
* SQL> select * from t1;
<img width="1175" height="377" alt="image" src="https://github.com/user-attachments/assets/8f7e4028-96a2-4f82-b13b-4625ea11e0b3" />
