# Deliverable 1

### 1. What is a web server?

A web server is software that stores, processes, and delivers website content to users through the internet. When someone visits a website, their browser sends a request to the web server. The server responds by sending website files, such as HTML, CSS, and images, back to the browser. Apache is one example of web server software. It allows computers to host websites and make them available to others.

### 2. What are some different web server applications?

#### Application 1: Apache HTTP Server

Apache HTTP Server is a free, open-source web server developed by the Apache Software Foundation. It is used to host websites and deliver web pages to users. Apache supports different features, including security, website configuration, and additional modules.

- **Website:** https://httpd.apache.org/
- **Available for:** Linux, Windows, macOS, and most Unix-like systems
- **Latest Version:** Apache HTTP Server 2.4.71 https://httpd.apache.org/download.cgi#apache24

#### Application 2: NGINX

NGINX is an open-source web server that can also work as a reverse proxy, content cache, and load balancer. It is known for its flexibility, high performance, and low use of computer resources. NGINX can also handle TCP and UDP connections and work as a mail proxy server.

**Website:** https://nginx.org/en/
**Availability:** Linux, Windows, macOS, FreeBSD, and other operating systems.
**Latest Version:**
- Mainline: 1.31.10
- Stable: 1.30.8
https://nginx.org/en/download.html

#### Application 3: Microsoft Internet Information Services (IIS)

Internet Information Services (IIS) is a web server developed by Microsoft. It allows users and organizations to host websites and web applications. IIS works with Windows and includes tools for managing websites, security, and server settings.

- **Website:** https://www.iis.net/
- **Available for:** Microsoft Windows and Windows Server.
- **Latest Version:** IIS 10.0 https://www.iis.net/downloads

### 3. What is virtualization?

Virtualization is a technology that allows one physical computer to run multiple virtual computers. Each virtual computer can have its own operating system, memory, storage, and other resources.

### 4. What is VirtualBox?

VirtualBox is a virtualization program developed by Oracle. It allows users to create and run virtual machines on their computers.

### 5. What is a virtual machine?

A virtual machine (VM) is a computer created through virtualization software. It acts like a physical computer but runs virtually using the resources of the actual computer. A virtual machine can have its own operating system, memory, processor resources, and virtual hard drive.


### 6. In the context of virtualization, what does host machine and guest machine mean?

- **Host Machine:** The physical computer that runs the virtualization software. It provides the hardware resources needed to operate virtual machines.

- **Guest Machine:** The virtual computer running inside the host machine. It has its own operating system and uses resources provided by the host.

### 7. What is Debian?

Debian is a free and open-source operating system based on Linux. It is developed and maintained by a community of volunteers and software developers.

### 8. What is a firewall?

A firewall is a security system that monitors and controls incoming and outgoing network traffic. It helps protect computers and networks by allowing or blocking connections based on security rules. Firewalls are important because they help prevent unauthorized access to a system.

### 9. What is SSH?

SSH stands for Secure Shell. It is a network protocol that allows users to securely connect to and control another computer over a network. SSH encrypts the connection so that information exchanged between the two computers is protected.

The default SSH port is 22.

### 10. What is an IP address?

An IP address (Internet Protocol address) is a numerical address assigned to a device on a network. It is used to identify devices and allow them to communicate with each other. There are two main types of IP addresses, 

- **IPv4:** Uses four numbers separated by periods. Example: `192.168.1.10`.
- **IPv6:** Uses a longer hexadecimal format to provide a much larger number of available addresses.

### 11. What is a network mask?

A network mask, also called a subnet mask, is used to identify which part of an IP address represents the network and which part represents an individual device.

### 12. What is a port? (In the context of networking/computers)

A port is a number used by a computer to identify a specific service or application communicating over a network . Different applications use different port numbers to receive network connections.
Some common examples:

- **Port 22:** SSH.
- **Port 80:** HTTP (regular web traffic).
- **Port 443:** HTTPS (secure web traffic).

### 13. What is port forwarding?

Port forwarding is a networking technique that directs incoming network traffic from one port to another destination.

### 14. What is localhost? (In the context of networking/computers)

Localhost is a hostname that refers to the computer currently being used. It allows a computer to communicate with itself instead of connecting to another computer over a network. Localhost is commonly used when testing websites and network applications.

### 15. What does this IP address represent: 127.0.0.1?

The IP address `127.0.0.1` is the IPv4 loopback address. It refers to the computer itself. It is used when a computer needs to communicate with its own network services. This address is also associated with the hostname localhost.

### 16. What is Git?

Git is a free, open-source version control system used to track changes made to files and projects. It allows users to save different versions of their work, review previous changes, and work with other people on the same project.

### 17. What is GitHub?

GitHub is an online platform used to store, manage, and share projects that use Git. It allows users to upload repositories, track project changes, collaborate with others, and keep their work available online.

## Concepts I Did Not Understand

### Systemctl

Systemctl is a command used in Linux to manage system services. It can start, stop, restart, and check the status of services.

For example, `systemctl status apache2` can be used to check whether the Apache web server is running.
