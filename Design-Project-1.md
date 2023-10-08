## Goals and Milestones

For the first sprint, my goal was primarily to get a handle on the tools I'm planning to use further down the line - namely ZAP. The secondary goal was to begin development of standards to judge clients against, related specifically to what ZAP is capable of without manual testing. 

### Milestones

* Famliarize myself with ZAP, testing it against an [intentionally vulnerable WebApp](https://github.com/digininja/DVWA)
* Begin creating documentation based on ZAP's usage to train new users
* Research and compile resources to help build out standards to test clients against

## Documentation

### Damn Vulnerable Web Application (DVWA)

* I followed this [video](https://www.youtube.com/watch?v=WkyDxNJkgQ4) created by the current maintainer of DVWA for the installation and setup. The guide uses VirtualBox64, but it worked fine enough on VMWare.
Firstly, perform basic setup on the Kali box, and then we can begin installation. 
```git clone https://github.com/digininja/DVWA.git
sudo mv DVWA /var/www/html```
This is the DVWA repo, start by cloning it, and moving it into the apache webroot. Both Git and Apache should come pre-installed with most versions of Kali.
Next start apache - ``service apache2 start``, and navigate to ``localhost/DVWA``
This should result in an error screen because of a missing config. For our purposes, the default config is fine so it just needs to be renamed.
```cd /var/www/html/DVWA
cp config/config.inc.php.dist config/config.inc.php
```
Within the config file, there's some default login information. We're using this for testing, so the default login can be unchanged. If you do decide to change any of this information, make sure its internally consistent with some of the steps later down the line.
Next, we need to make the database. Start mariaDB and **start the database as root**.
```
service mariadb start
sudo -i
mysql
```
Next, we're going to create a new database and users. Make sure not to ignore any errors that happen while running these commands. If you changed any information in the config file above, make sure that the commands here are consistent with that changed information, or else it will not work.
```
mysql> create database dvwa;
mysql> create user dvwa@localhost identified by 'p@ssw0rd';
mysql> grant all on dvwa.* to dvwa@localhost;
mysql> flush privileges;
```
After this, confirm that you can log into the database as a non-root user using the account that was just created - 
``mysql -u dwva -p``
<br>
Finally, navigate to ``localhost/DWVA/setup.php`` and hit the "create database" button. If everything was done properly, it should create the database and provide a link to the login page. From this point, log in and the base configuration is complete. This is all that is necessary, but there is optional configuration that can be done. I stopped here though, because I'm only planning to use DWVA as a dummy target to test out ZAP.

### Zed Attack Proxy (ZAP)

