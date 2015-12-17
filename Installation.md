There are two methods for installing BZiON, a guided method and a manual method. The guided method uses Composer to lead you through all of the manual steps with prompts to that will lead you through database migration and setting up your configuration file.

#### Guided installation

1. If you do not have PHP Composer installed, install it

    ```bash
    curl -sS https://getcomposer.org/installer | php
    sudo mv composer.phar /usr/local/bin/composer # Optional - if you don't run this step, you will need to use the path of the new composer.phar file every time you invoke it
    ```

2. Go to the directory where you want to install BZiON

      `cd league`

3. Install the required libraries using Composer via the `composer.phar` file

      `composer create-project allejo/bzion --keep-vcs --no-dev -s dev .`

4. Make sure that the app and web/assets/imgs/avatars/ directories are writable by you and the web server:

    ```bash
    bash app/setup-acl.sh
    ```

5. Point your web server to the `web` folder in the BZiON root directory

#### Manual installation

1. Clone BZiON and visit its directory if you haven't done that already

    ```bash
    git clone https://github.com/allejo/bzion.git league
    cd league
    ```

2. If you do not have PHP Composer installed, install it

    ```bash
    curl -sS https://getcomposer.org/installer | php
    sudo mv composer.phar /usr/local/bin/composer # Optional - if you don't run this step, you will need to use the path of the new composer.phar file every time you invoke it
    ```

3. Get the git submodules

    ```bash
    git submodule update --init
    ```

4. Get the rest of our dependencies using composer

    ```bash
    composer install --no-dev -o
    ```
<small>The `--no-dev` option tells composer to only install dependencies required for production and ignore debugging, testing, code documentation or any other development-specific packages. `-o` will optimize PHP class autoloading at the expense of some RAM in order to make server responses faster (~10 ms, saving 12% of the processing time of most requests).</small>
5. Copy `app/config.example.yml` to `app/config.yml` and edit the new file using your favorite editor

    ```bash
    cp app/config.example.yml app/config.yml
    nano app/config.yml
    ```

6. Create a MySQL database using the data defined in the `migrations/DATABASE.sql` file
7. Apply the database migrations

    ```bash
    vendor/bin/phinx migrate -e main
    ```

8. Clear the cache for the production environment

    ```bash
    composer clear prod
    ```

9. Initialize the changelog so that you don't see what changed before your installation

    ```bash
    app/console bzion:changes --read -e prod
    ```

10. Make sure that the app and web/assets/imgs/avatars/ directories are writable by you and the web server:

    ```bash
    bash app/setup-acl.sh
    ```

11. Point your web server to the `web` folder in the BZiON root directory
12. Make sure that everything works and congratulate yourself for the hard work

    ```bash
    app/console bzion:success -e prod
    ```