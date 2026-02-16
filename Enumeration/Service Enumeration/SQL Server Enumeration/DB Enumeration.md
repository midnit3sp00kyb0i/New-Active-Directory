# Enumerate Databases
List databases:
```cmd-session
SELECT name FROM master.dbo.sysdatabases
```
Select database:
```cmd-session
USE htbusers
```
# Enumerate Tables
List tables:
```cmd-session
SELECT table_name FROM htbusers.INFORMATION_SCHEMA.TABLES
```
Dump table:
```cmd-session
SELECT * FROM users
```