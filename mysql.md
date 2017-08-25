[documentation](https://dev.mysql.com/doc/)  

[MySQL 5.7 Reference Manual](https://dev.mysql.com/doc/refman/5.7/en/)  

setup  

OS: windows  

steps:
1. download community zip file  
2. extract the zip file   
3. initialize the data folder, note: --initialize-insecure to get the root password as null, change the password: set password for root@localhost=password('123456');
4. start the server in command line: mysqld.exe --console --skip-grant-tables  
5. start the client in another command window: mysql.exe  

helps:  
> mysqld.exe --verbose --help  

usage:  
mysql> show databases;  
mysql> create database db_name;  
mysql> use db_name;  
mysql> create table tb_employee  
 (  
    id int not null auto_increment key,  
    lastname varchar(50) not null,  
    firstname varchar(50) not null  
  );


[Download Connector/J](https://dev.mysql.com/downloads/connector/j/)