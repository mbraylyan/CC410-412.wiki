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
```
git clone https://github.com/digininja/DVWA.git
sudo mv DVWA /var/www/html
```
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

![image](https://github.com/mbraylyan/CC410/assets/71139353/3ac057fc-b882-4230-affe-74e5f7b562a8)


![image](https://github.com/mbraylyan/CC410/assets/71139353/85e7c87f-bc8c-46e6-9959-d30aa8c47491)


### Zed Attack Proxy (ZAP)

The installation and setup for ZAP is pretty simple, navigate to https://www.zaproxy.org/download/ and download the relevant version. I recommend following the provided quick start guide, and going through the manual explore HUD tutorial on the application. 

### Scanning DVWA on localhost with ZAP

From the manual explore Window on DVWA, launch the browser with HUD enabled using Firefox. 

![image](https://github.com/mbraylyan/CC410/assets/71139353/4cee6771-80eb-4507-a06a-12b4e3ef0130)

Launch the browser, and log into the account. From there, on the right side of the HUD, there should be an option to start a manual scan. Let it run, and at the end you should get a ton of alerts, as DVWA is intentionally vulnerable. The alerts have quite a lot of information about the various vulnerabilities.

![image](https://github.com/mbraylyan/CC410/assets/71139353/e4266a65-e194-4b9e-88f8-4dcdb816abec)

### Outcomes

Generally, I'd say I'm far more familiar with ZAP than when I started. I feel comfortable in my ability to use the active scanning and manual exploration features. There's definitely still more to explore with ZAP - primarily regarding contexts. As I understand, ZAP contexts can help a scan get to its intended location and scan according to specifications. This also ties heavily in with script integration in ZAP, and I'm not skilled with writing scripts, so my current understanding of this is heavily limited, but is something I'm planning to further investigate.
<br>
I've begun doing research into the creation of standards based primarily on the [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/). I have yet to hit a significant milestone in this task, but I am far more familiar with the OWASP advised guidelines than before.
<br>
Finally, the only milestone I feel like I have yet to progress is the creation of content for teaching ZAP to team members. Beyond the information provided on the ZAP quick start guide, I don't feel comfortable enough in ZAP to properly create a guide for it yet.

## To Do

* ZAP Scripting, Contexts, and attacking another simulated target
* ZAP tutorial creation/compilation
* Creation/adoption of guidelines/standards
* Creation of report templates
* Potential automation of templates?
* Amend LC Risk Assessment Kickoff meeting information requirements to include information relevant to WebApp scanning (do you have a WebApp we should scan, etc)
* Proof of concept report following the defined processes before doing this in a real environment