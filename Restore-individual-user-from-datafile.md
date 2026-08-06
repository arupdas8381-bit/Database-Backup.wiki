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

## step 2 : take full backup
* SQL> !rman target/
* RMAN> list backup;
* RMAN> backup database plus archivelog;
<img width="1282" height="392" alt="image" src="https://github.com/user-attachments/assets/9e46c3b7-e4e6-46a3-9051-468a2b8cb1c6" />
<img width="1906" height="762" alt="image" src="https://github.com/user-attachments/assets/648167b1-fbc7-4359-81c0-5887c0300e12" />
***

## step 3 : Open datafile name and create a user
* (2nd terminal)
* SQL> select name from v$datafile;
* SQL> SQL> create user arup identified by oracle default tablespace users quota 1g on users;
* SQL> grant create session, create table to arup;
<img width="1682" height="645" alt="image" src="https://github.com/user-attachments/assets/626f9ecb-f8ae-407c-be21-74c2eade7bc9" />
***

## Step 4 : Login with user "arup" and create table
(3rd terminal)
$ . oraenv
$ ? prod
$ sqlplus [user]/[password]

