# 1. **RESTORE SP-FILE**

## step by step process
### step 1 : Select Database and startup
* $ cat /etc/oratab
* $ . oraenv
* $ ? prod
* $ sqlplus / as sysdba
* SQL> startup;
<img width="1217" height="805" alt="image" src="https://github.com/user-attachments/assets/d6551801-48f7-4f13-aae3-9754def4bafb" />
<img width="1110" height="532" alt="image" src="https://github.com/user-attachments/assets/fadaa9ed-4758-48bb-91ba-7afe74ec5fb7" />
***

### step 2 : Check archive mode & check backup location
* SQL> archive log list; (it should be in enable mode)
* SQL> show  parameter reco;
* $ cd /u01/app/oracle/fast_recovery_area/ (switch terminal)
* $ ll
* $ cd PROD/
* $ ll
* $ cd (if any backup happened early then autobackup and backupset directory will be there)

<img width="845" height="225" alt="image" src="https://github.com/user-attachments/assets/6d3f46e5-6725-4306-a1e0-616c08dd0b6d" />
<img width="1240" height="332" alt="image" src="https://github.com/user-attachments/assets/5fc1556d-ef29-4b6a-a624-c0c475810622" />
<img width="1072" height="460" alt="image" src="https://github.com/user-attachments/assets/62ff29ba-a4c0-4cfd-be21-3be077f027b3" />
***

### step 3 : take full backup
* SQL> !rman target/
* RMAN> list backup;
* RMAN> backup database plus archivelog;
<img width="1282" height="392" alt="image" src="https://github.com/user-attachments/assets/60f4a56b-d803-4a4e-ae71-c2f285460b75" />
<img width="1906" height="762" alt="image" src="https://github.com/user-attachments/assets/e021aa3c-c69a-4ae8-89c2-1254c8092294" />
***

### step 4 : Database shutdown and and remove spfile
* (in 2nd terminal)
* . oraenv
* ? prod
* $ sqlplus / as sysdba
* SQL> shut immediate;
* (in 3rd terminal)
* . oraenv
* ? prod
* $ cd $ORACLE_HOME/dbs
* $ ls -ltr
* $ rm spfileprod.ora
<img width="1197" height="612" alt="image" src="https://github.com/user-attachments/assets/69ab98a7-35a5-41de-b18f-b70c94552be5" />
<img width="1137" height="567" alt="image" src="https://github.com/user-attachments/assets/a21c6a2c-930e-4f0f-801c-fc4b52b590a1" />
***

### step 5 : Enter RMAN & startup from rman 
#### [rman is a powerful tool in can generate a temporary startup in absence of SP/P file.]
* SQL> !rman target/
* RMAN> startup nomount;
* restore spfile from '/u01/app/oracle/fast_recovery_area/PROD/autobackup/2026_07_29/o1_mf_s_1239865248_o6loy8j2_.bkp';
<img width="1257" height="747" alt="image" src="https://github.com/user-attachments/assets/817117ea-2ac3-4619-98aa-f7e047d7a51f" />
<img width="1906" height="350" alt="image" src="https://github.com/user-attachments/assets/4027db8d-cb8c-4596-adba-74f7a3455aee" />
***

### step 6 : shutdown rman and startup from spfile
* RMAN> shutdown immediate;
* RMAN> startup;
<img width="941" height="487" alt="image" src="https://github.com/user-attachments/assets/a78665b0-616f-4998-8da7-0e15afd944a4" />

