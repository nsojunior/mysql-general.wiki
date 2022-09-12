hello!

today we are going to migrate a MySQL Database to OCI!

The source database may be on-premises or at any other cloud service that offers a fork of MySQL as managed services, for instances AWS RDS or Aurora, Google CloudSQL, Azure Database for MySQL and several others.

In order to star we need:

* Source MySQL database provisioned, in this case I am using AWS RDS
* Target MySQL HeatWave service provisioned in OCI
* Compute instance (VM) provisioned with Oralce Linux 8 or any other Linux compatible with mysql-shell, for more info -> [Download MySQL Shell](https://dev.mysql.com/downloads/shell/)
