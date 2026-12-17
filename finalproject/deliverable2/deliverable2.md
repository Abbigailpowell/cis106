# Deliverable 2

## 1. What are the server hardware specifications (virtual machine settings)?

![Virtual settings](d2sys.png)

## 2. What is the Debian Login Screen?

![Debian login](d2login.png)

## 3. What is the IP address of your Debian Server Virtual Machine?

The command used to find the IP address is: `hostname -I`

![IP Addresss](d2host.png)

## 4. How do you work with the Firewall in Debian?

### Command Name

* **Description**: UFW is a firewall tool used to manage network traffic and control which connections are allowed or blocked.

* **Formula/Syntax**: `sudo ufw + option + argument`

* **Examples**:
    * How do you check if the Firewall is running?
        * By using the command `sudo ufw status`
    * How do you disable the Firewall?
        * By using the command `sudo ufw disable`
    * How do you add Apache to the Firewall?
        * By using the command `sudo ufw allow 'Apache'`

## 5. What different commands do we use to work with Apache?

**1. What is the command you use to check if Apache is running?**
* The command is: `sudo systemctl status apache2`

![Apache active](d2run.png)

**2. What is the command you use to stop Apache?**
* The command is: `sudo systemctl stop apache2`

![Apache stop](d2stop.png)

**3. What is the command you use to restart Apache?**
* The command is: `sudo systemctl restart apache2`

![Apache restart](d2restart.png)

**4. What is the command used to test Apache configuration?**
* The command is: `sudo apachectl configtest`

![Configuration](d2config.png)

**5. What is the command used to check the installed version of Apache?**
* The command is: `apache2 -v`

![Apache version](d2version.png)

6. What are some common configuration files for Apache?

Main configuration file: /etc/apache2/apache2.conf

Ports configuration: /etc/apache2/ports.conf

Available websites: /etc/apache2/sites-available/

Enabled websites: /etc/apache2/sites-enabled/

Available modules: /etc/apache2/mods-available/

Enabled modules: /etc/apache2/mods-enabled/



7. Where does Apache store logs?

The directory is: /var/log/apache2/

Description: This directory stores Apache log files.

access.log records website requests and visits.

error.log records errors and problems with Apache.


8. What are some basic commands we can use to review logs?

sudo cat /var/log/apache2/access.log – Displays website access logs.

sudo cat /var/log/apache2/error.log – Displays Apache error logs.

sudo tail /var/log/apache2/error.log – Displays the most recent error messages.

sudo tail -f /var/log/apache2/error.log – Continuously displays new error messages.

sudo journalctl -u apache2 – Displays Apache service logs.