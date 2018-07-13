## Updating
Existing deployments of ClientCal can be safely updated in-place using a three step workflow.

### Prerequisites
 * Updating ClientCal source:

   If the ClientCal was initially copied to the deployment system using a version control system, it can be updated the same way:
     ```sh
     cd clientcal
     git update
     ```

### Update workflow

 1. Use `composer update` to upgrade and install any new dependencies.

    ```sh
    composer update
    ```

 1. Use the [**config update utility**](./Utilities#configuration-update-utility) command-line script to upgrade the existing ClientCal configuration.

    ```sh
    php bin/config-update.php
    ```

 1. Use the [**database update utility**](./Utilities#database-update-utility) command-line script to apply database schema updates (database migrations).

    ```sh
    php bin/db-update.php
    ```