# Redmine

## Installation Guide:

### 1. Installing Dependencies:

1. **Update & Upgrade:**
    ```bash
    sudo apt-get update && sudo apt-get upgrade -y
    ```

2. **Install Required Packages:**
    ```bash
    sudo apt install -y apache2 ruby ruby-dev build-essential libapache2-mod-passenger libmysqlclient-dev
    ```

3. **Install Local MySQL:**
    ```bash
    sudo apt install -y mysql-server
    ```

### 2. Redmine - Download and Extraction:

1. **Download (Can be done via SVN Repo or SCP/FTP):**
    - **SVN:**
        ```bash
        svn co https://svn.redmine.org/redmine/branches/5.1-stable redmine-5.1
        ```
    - **SCP or FTP:**
        1. Download from Redmine's official website.
        2. If downloaded as .zip, extract the file after transferring. If downloaded as .tar.gz, extract it after transferring to your server:
            ```bash
            sudo tar -xvzf ~/redmine.tar.gz
            ```

2. **Create a symlink to remove the version reference:**
    ```bash
    sudo ln -s redmine-5.0.1 redmine
    ```

### 3. Setting Up the Database:

1. **Create a Database:**
    ```bash
    sudo mysql
    ```
    ```sql
    CREATE DATABASE redmine CHARACTER SET utf8mb4;
    ```

2. **Create an application access user:**
    ```sql
    CREATE USER 'redmine'@'localhost' IDENTIFIED BY 'DEFINE_YOUR_PASSWORD_HERE';
    GRANT ALL PRIVILEGES ON redmine.* TO 'redmine'@'localhost';
    FLUSH PRIVILEGES;
    ```
    [OPTIONAL] **Restoring a Database:**
    ```bash
    sudo mysql -u redmine -p redmine < dump_redmine.sql
    ```

    - *The database to be populated with the dump must be empty to avoid conflicts.*

### 4. Editing the Database Configuration File:

1. **Copy the example file:**
    ```bash
    cd /opt/redmine
    cp config/database.yml.example config/database.yml
    ```

2. **Edit the configuration file and update it with your database information:**
    ```bash
    vi config/database.yml
    ```

3. **Save and exit the editing mode:**
    ```bash
    :wq
    ```

### 5. Installing Ruby Dependencies:

1. **Install bundler:**
    ```bash
    sudo gem install bundler
    sudo bundle install
    ```

### 6. Running "Essential" Scripts:

1. **Generate the environment secret token:**
    ```bash
    bundle exec rake generate_secret_token
    ```

2. **Run the database migration script:**
    ```bash
    sudo RAILS_ENV=production bundle exec rake db:migrate
    ```

3. **Load default data values for new additions:**
    ```bash
    sudo RAILS_ENV=production bundle exec rake redmine:load_default_data
    ```

4. **After migrating the database, remember to reinstall your plugins:**
    ```bash
    sudo bundle exec rake redmine:plugins:migrate RAILS_ENV=production
    ```

### 7. Configuring Apache:

1. **Generate the environment secret token:**
    ```bash
    cd /etc/apache2/sites-available
    ```

2. **Create the redmine.config configuration file with the following (VirtualHost) content:**
    ```bash
    vi redmine.config
    ```
    ```apache
    <VirtualHost *:80>
        ServerName redmine.example.com
        RailsEnv production
        DocumentRoot /opt/redmine/public
    
        <Directory "/opt/redmine/public">
            Allow from all
            Require all granted
        </Directory>
    
        ErrorLog ${APACHE_LOG_DIR}/redmine_error.log
        CustomLog ${APACHE_LOG_DIR}/redmine_access.log combined
    </VirtualHost>
    ```

3. **Disable default Apache sites:**
    ```bash
    sudo a2dissite 000-default.conf
    ```

4. **Enable Redmine configurations:**
    ```bash
    sudo a2ensite redmine.config
    ```

5. **Reload Apache:**
    ```bash
    sudo systemctl reload apache2
    ```