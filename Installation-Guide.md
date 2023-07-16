Within this page you can find instructions on how to install for both the client and server.

# Server

In theory, any device connected to your network can be used as a server. I recommend using a dedicated Raspberry Pi, as they are inexpensive and provide reasonable performance (for that reason, the commands shown below are specific for a Raspbian/Debian system. However, the steps to install would be the same for any system).

1. Install MariaDB as the MySQL database <br/>
`sudo apt-get install mariadb-server`

2. Secure your MySQL installation by setting a password for the `root` user. <br/>
`sudo mysql_secure_installation` <br/>
**N.B. For a more secure installation, answer `Y` to all `Y`/`N` prompts**

3. Access the MySQL server. Enter your password when prompted. <br/>
`sudo mysql -u root -p`

4. Run the commands in the `database.sql` to setup the `documentation` database

5. Create a new user to access the database securely <br/>
`CREATE USER '<USERNAME>'@'%' IDENTIFIED BY '<PASSWORD';` <br/>
`GRANT SELECT, UPDATE, INSERT, DELETE ON documentation.* to '<USERNAME>'@'%';`

6. Flush the privilege table to finalise the creation of the database and user <br/>
`FLUSH PRIVILEGES;` 

7. Edit the bind address in `/etc/mysql/mariadb.conf.d/50-server.cnf` to be `0.0.0.0` to allow connections from other devices on your network

This sets up your server so that it can receive connections from any device on your local network, but no wider than that. If you wish to access the database from a different network, consider setting up port forwarding (although beware, this makes your network considerably less secure).

# Client

The client application is written in python, so ensure your device can support this and has python 3.8 or newer installed before continuing.

1. Install the required dependencies <br/>
`pip install mysql-connector-python pymysql`

2. Clone the repository <br/>
`git clone https://github.com/RM220507/DocumentationDatabase.git`

3. Enter the cloned folder <br/>
`cd DocumentationDatabase`

4. Add your server details to the `connection_data.json` file

5. Change the path to icon and connection_data files to be correct for your device (to allow your to create easy shortcuts)

6. Run `main.py` to start the app