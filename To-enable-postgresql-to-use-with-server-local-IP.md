1. Configuration parameter in PostgreSQL that specifies the IP addresses on which the server should listen for incoming connections from client applications.
* add ```listen_addresses = '*'```
* to ```/etc/postgresql/<postgres_version>/main/postgresql.conf```
2. Received indicates that there is no entry in the pg_hba.conf file for the IP address of the client machine you are trying to connect from.
* add```host    all             all             0.0.0.0/0               md5```
* to```/etc/postgresql/14/main/pg_hba.conf```
3. Do not forget to restart you service: ```sudo systemctl restart postgresql```