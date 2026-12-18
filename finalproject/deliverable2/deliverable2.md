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

- **Check if the Firewall is running:**
  - Command: `sudo ufw status`
  - Description: Displays whether the firewall is active or inactive.

- **Disable the Firewall:**
  - Command: `sudo ufw disable`
  - Description: Turns off the UFW firewall.

- **Add Apache to the Firewall:**
  - Command: `sudo ufw allow 'Apache'`
  - Description: Allows Apache web server traffic through the firewall.

## 5. What different commands do we use to work with Apache?

**1. What is the command you use to check if Apache is running?**
* The command is: `sudo systemctl status apache2`

- **Description:** Checks whether Apache is running.

![Apache active](d2run.png)

**2. What is the command you use to stop Apache?**
* The command is: `sudo systemctl stop apache2`

- **Description:** Stops the Apache web server.

![Apache stop](d2stop.png)

**3. What is the command you use to restart Apache?**
* The command is: `sudo systemctl restart apache2`

- **Description:** Restarts the Apache web server.

![Apache restart](d2restart.png)

**4. What is the command used to test Apache configuration?**
* The command is: `sudo apachectl configtest`

- **Description:** Checks Apache configuration files for syntax errors.


![Configuration](d2config.png)

**5. What is the command used to check the installed version of Apache?**
* The command is: `apache2 -v`

- **Description:** Displays the installed Apache version.

![Apache version](d2version.png)

**6. What are some common configuration files for Apache?**

- Main configuration file: `/etc/apache2/apache2.conf`
- Available modules: `/etc/apache2/mods-available/`
- Enabled modules: `/etc/apache2/mods-enabled/`
- Available websites: `/etc/apache2/sites-available/`
- Enabled websites: `/etc/apache2/sites-enabled/`
- Ports configuration: `/etc/apache2/ports.conf`

**7. Where does Apache store logs?**

Apache stores its log files in the following directory:

`/var/log/apache2/`

- `access.log`: Records website requests and visits.
- `error.log`: Records errors and problems with Apache.


**8. What are some basic commands we can use to review logs?**

`sudo cat /var/log/apache2/error.log` – Displays Apache error logs.

![log](d2log1.png)

`sudo tail /var/log/apache2/error.log `– Displays the most recent error messages.

![log](d2log2.png)

`sudo journalctl -u apache2 `– Displays Apache service logs.

![log](d2log3.png)
