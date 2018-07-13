Completing the installation of ClientCal involves 5 steps (after you have copied the source somewhere).

```sh
git clone https://github.com/katmore/clientcal.git 
cd clientcal
```

### Step 1
**Composer update**

Use `composer update` to install the necessary dependencies.
```sh
composer update
```

### Step 2
**MySQL Preparation**

A MySQL (or MariaDB) database must be provisioned along with a MySQL user with corresponding permissions by external means, such as with the mysql console.

```txt
mysql> CREATE DATABASE clientcal;
mysql> GRANT ALL ON clientcal.* TO 'clientcal'@'localhost' IDENTIFIED BY ...
```

### Step 3
**Initialize configuration**

Use the command-line [**config update utility**](./Utilities#configuration-update-utility) to customize and properly configure the local clientcal installation.

```sh
php bin/config-update.php
```

### Step 4
**Initialize Database**

Use the the command-line [**database update utility**](./Utilities#database-update-utility) to install the latest database structure.

```sh
php bin/db-update.php
```

### Step 5
**Create a web user**

Use the command-line [**user manager utility**](./Utilities#user-manager-utility) to create at least one web user that can login to the ClientCal web application.

```sh
php bin/web-user.php add my_user
```