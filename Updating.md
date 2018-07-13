## Update Workflow
Active deployments of ClientCal can be safely upgraded in-place using a 3 step workflow.

The ClientCal source itself can be updated using the same means as when it was copied to a local system initially.

```sh
cd clientcal
git update
```

### Update Workflow - Step 1
Use `composer update` to upgrade and install any new dependencies.
```sh
composer update
```

### Update Workflow - Step 2
Use the [**config update utility**](./Utilities#configuration-update-utility) command-line script to safely upgrade the existing ClientCal configuration.

```sh
php bin/config-update.php
```

### Update Workflow - Step 3
Use the [**database update utility**](./Utilities#database-update-utility) command-line script to safely apply database schema updates (database migrations).

```sh
php bin/db-update.php
```