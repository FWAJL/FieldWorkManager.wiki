---------------------------------
### Installation to local machine
---------------------------------
PREREQUISITES:
- PHP 5.3+ server
- MySQL 5+

Tools recommended:
- NetBeans 7.3+
- MySQL Workbench 6.0+
- Git

Then, follow the steps below:
- Retrieve the repository doing "git clone https://github.com/FWAJL/FieldWorkAssistantMVC.git"
- With MySQL Workbench, run the script "Installation/baiken_fwm_1_db_script_for_developer.sql"
- Add a user via SQL Workbench like shown on the images in "/Installation" folder. 
- Setup your PHP Document Root so the URL to access the website is something: http://localhost/FieldWorkAssistant/login. 

You will find the database details to use here: "/Applications/PMTool/Config/appsettings.xml". Following the three steps means nothing needs to be changed to run the website.
On the login page, enter the credentials test / test to login.