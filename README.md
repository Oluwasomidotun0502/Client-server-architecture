# Remote MySQL Client-Server Setup

This repository demonstrates setting up a **remote MySQL server** on AWS EC2 and connecting a client from a separate EC2 instance.  
It includes scripts, SQL commands, and documentation for deployment and testing.

---

## Project Structure

- `client/` — Client-side scripts for connecting to MySQL remotely.
- `server/` — Server-side configuration and SQL scripts.
- `docs/` — Screenshots, diagrams, and detailed documentation.


## Simple Client Web Architecture Diagram
![01-client-web-architecture-diagram.png](images/01-client-web-architecture-diagram.png)
![02-client-architecture-diagram.png](images/02-client-architecture-diagram.png)

## Prerequisites

- Two EC2 instances:
  - MySQL Server (e.g., 50.17.112.28)
  - Client (e.g., 34.227.224.248)
- MySQL installed on server.
- Security groups configured to allow TCP 3306 from client.
- User with privileges created for remote access.
![03-server-and-client-instance.png](images/03-server-and-client-instance.png)
![04-mysql-client-security-group.png](images/04-mysql-client-security-group.png)
![05-mysql-server-security-groups.png](images/05-mysql-server-security-groups.png)


## Server Setup (MySQL Server)

1.  **Update packages**:

```
sudo apt update && sudo apt upgrade -y
```

2. Install MySQL Server:
```
sudo apt install mysql-server -y
```

3.Start MySQL service:
```
sudo systemctl start mysql
sudo systemctl enable mysql
sudo systemctl status mysql
```
![06-mysql-server-status.png](images/06-mysql-server-status.png)

4. Check MySQL listening port:
```
sudo netstat -tulnp | grep 3306
```
### Output should show 0.0.0.0:3306 (listening on all interfaces)


5. Configure MySQL to allow remote connections:

**Edit /etc/mysql/mysql.conf.d/mysqld.cnf:**
```
sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf
```
### Change:

[mysqld]
bind-address = 0.0.0.0
mysqlx-bind-address = 0.0.0.0
![07-server-configuration.png](images/07-server-configuration.png)
![08-sercer-configure.png](images/08-server-configured.png)

### Restart MySQL:
```
sudo systemctl restart mysql
```

# Client Setup (MySQL Client)

1. Install MySQL Client:
```
sudo apt update
sudo apt install mysql-client -y
```
2. Test connection to server (replace IPs with server private IP):
```
mysql -u somidotun -h 172.31.27.212 -p
```
**You should get the MySQL prompt if allowed by network and MySQL user privileges.**

## Create Remote User for Client Access

On the MySQL Server:
```
sudo mysql
```
### Run:
```
CREATE USER 'your preferred user'@'172.31.18.240' IDENTIFIED BY 'Password';
GRANT ALL PRIVILEGES ON *.* TO 'somidotun'@'172.31.18.240' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```
**Verify user and privileges**:
```
sudo mysql
SELECT user, host FROM mysql.user;
SHOW GRANTS FOR 'user'@'172.31.18.240';
EXIT;
```

# Test Client Connection

**From the Client EC2**:
```
mysql -u somidotun -h 172.31.27.212 -p
```

### Check databases:
```
SHOW DATABASES;
```
![09-client-server-connection.png](images/09-client-server-connection.png)

## Troubleshooting

**Connection timeout**:

Ensure MySQL is running: sudo systemctl status mysql

Ensure security group allows TCP 3306 from client IP

Ensure MySQL bind-address is 0.0.0.0

**Connection refused**:

Check if MySQL is listening: sudo netstat -tulnp | grep 3306

Verify no firewall (UFW) blocking: sudo ufw status

**User access denied**:

Verify MySQL user and host combination:
SELECT user, host FROM mysql.user;
SHOW GRANTS FOR 'somidotun'@'172.31.18.240';


## Self-Study

1. Ping and Traceroute Network Diagnostic Utilities

Ping: Tests host reachability and measures round-trip time.

Traceroute: Displays the route packets take to the destination and identifies delays.

Example:

ping 8.8.8.8
traceroute 8.8.8.8

2. Basic SQL Commands

SHOW DATABASES, CREATE DATABASE, DROP DATABASE, CREATE TABLE, SHOW CREATE TABLE, INSERT, SELECT

Practice commands help understand database structure, table creation, and data insertion.

Example workflow:
```
CREATE DATABASE test_db;
USE test_db;
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(50)
);
INSERT INTO users (id, name) VALUES (1, 'Alice');
SELECT * FROM users;
SHOW CREATE TABLE users;
DROP DATABASE test_db;
```

### Conclusion:
This self-study reinforced network troubleshooting and SQL skills, essential for reliable client-server architecture deployment.