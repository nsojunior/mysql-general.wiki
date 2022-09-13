hello!

today we are going to migrate a MySQL Database to OCI!

The source database may be on-premises or at any other cloud service that offers a fork of MySQL as managed services, for instances AWS RDS or Aurora, Google CloudSQL, Azure Database for MySQL and several others.

In order to star we need:

* Source MySQL database provisioned, in this case I am using AWS RDS
* Target MySQL HeatWave service provisioned in OCI
* Compute instance (VM) provisioned with Oralce Linux 8 or any other Linux compatible with mysql-shell, for more info -> [Download MySQL Shell](https://dev.mysql.com/downloads/shell/)
* Create bucket in OCI to store the exported DB
* Install mysql-shell on compute instance `sudo yum install mysql-shell`
* Set up secure access from compute instance to OCI to allow mysql-shell to connect to the buckets services
  * Create .oci/config file with OCI credentials found in OCI Consolde -> Profile menu -> User settings -> API Keys
  * Copy the API Key's private key created in previous step to the compute instance
* Connect to the source MySQL using mysql-shell `mysqlsh <user>@<host>` and provide the password requested.
  * for the demo: `mysqlsh admin@db-rds-2-mds.cgi3cyda05dn.us-east-1.rds.amazonaws.com`
* Run the following command to dump the data to the bucket: `util.dumpSchemas(["<schema>"], "<bucket-folder", {dryRun:<true|false>, consistent:<true|false>, threads: <threads count>, ociConfigFile: "<oci-config-file-path>", osBucketName: "<bucket-name>", osNamespace: "<namespace>", ocimds: true, compatibility: ["strip_definers", "strip_restricted_grants", "create_invisible_pks", "force_innodb"]})`
  * find more details at [MySQL Shell 8.0 :: 11.6 Dump Loading Utility](https://dev.mysql.com/doc/mysql-shell/8.0/en/mysql-shell-utilities-load-dump.html) and [MySQL Shell Dump & Load part 1: Demo!](https://dev.mysql.com/blog-archive/mysql-shell-dump-load-part-1-demo/)
  * for the demo: `util.dumpSchemas(["world"], "world-db-folder", {dryRun:true, consistent:false, threads: 8, ociConfigFile: "/home/opc/.oci/config", osBucketName: "bucket-rds2mysql", osNamespace: "idazzjlcjqzj", ocimds: true, compatibility: ["strip_definers", "strip_restricted_grants", "create_invisible_pks", "force_innodb"]})`



