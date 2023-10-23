Welcome to the Tah-Rean wiki!
[Tahrean.com](https.tahrean.com)  
**1. First, refresh your server’s local package index by running the following command:**
```
sudo apt update
```  
**2. Then, install the Postgres package along with a -contrib package that adds some additional utilities and functionality:**
```
sudo apt install postgresql postgresql-contrib
```  
**3. Ensure that the service is started:**
```
sudo systemctl start postgresql.service
```  
**4. By default, Postgres uses a concept called "roles" to handle authentication and authorization.**
 These are, in some ways, similar to regular Unix-style users and groups. Upon installation, Postgres is set up to use ident authentication, meaning that it associates Postgres roles with a matching Unix/Linux system account. If a role exists within Postgres, a Unix/Linux username with the same name is able to sign in as that role.  
**5. The installation procedure created a user account called `postgres` that is associated with the default Postgres role. You can switch over to the `postgres` account on your server by running the following command:**
```
sudo -i -u postgres
```
* List user:
```
psql -c '\du'
```  
**6. Then you can access the Postgres prompt by running:**
```
psql
```  
**7. Create a new user with a password by running the following commands:**
```
sudo -u postgres createuser --interactive
Enter name of role to add: <username>
Shall the new role be a superuser? (y/n) y
sudo -u postgres psql
ALTER USER <username> WITH PASSWORD '<password>';
```
***OR***
```
sudo -u postgres createuser <name> -P
```
  
* remine. Do not miss add `;`.  

**8. To create a new database in PostgreSQL, you can run the following command while logged in as the `postgres` user:**
```
createdb <database>
```
* To list all PostgreSQL databases, you can use the following command in the terminal:
```
psql -c '\list'
```
  
**9. To grant permissions to the user on the database, connect to the PostgreSQL shell by running:**
```
sudo -u postgres psql
```  
**10. Then run the following command:**
```
GRANT ALL PRIVILEGES ON DATABASE <database> TO <username>;
```  
**Other commend for use in ```sudo -u postgres psql ```**
* To show port ```SHOW port;```
* ISSUE`ERROR:  cannot drop a template database`
> SOLUTION `UPDATE pg_database SET datistemplate='false' WHERE datname='<Database Name>';`.
* To list DATABASE `\l` or `\list`.
* To list DATABASE USER `\du`.
* To create user `CREATE USER <name> WITH PASSWORD '<password>';`.
* To create database `CREATE DATABASE <name>;`.
* To restart service `sudo systemctl restart postgresql`;
  
By default, the Postgresql database listens on port `5432`. If you want to change this port, you must edit the PGPORT environment variable in /etc/rc.
Enjoy your day. Thanks.