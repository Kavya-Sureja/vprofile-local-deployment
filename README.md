VProfile - Local Multi-Tier Application Deployment

1. Project Overview

This project involves setting up and running the VProfile Java web application in a local multi-tier environment using Vagrant and VirtualBox.

The application is deployed across five Linux virtual machines, with each machine handling a different service.

2. Environment Setup

I used Vagrant and Oracle VirtualBox to create and manage the virtual machines.

The environment consists of:

- web01 - NGINX Web Server
  IP: 192.168.56.11

- app01 - Apache Tomcat Application Server
  IP: 192.168.56.12

- rmq01 - RabbitMQ Message Broker
  IP: 192.168.56.13

- mc01 - Memcached Cache Server
  IP: 192.168.56.14

- db01 - MariaDB Database Server
  IP: 192.168.56.15

3. Application Architecture

The application follows a multi-tier architecture.

- Users access the application through the NGINX web server.
- NGINX forwards application requests to the Tomcat server.
- Tomcat runs the Java application.
- The application uses MariaDB for database operations.
- Memcached is used for caching.
- RabbitMQ handles messaging between application components.

4. Technologies Used

- Vagrant
- Oracle VirtualBox
- Linux
- NGINX
- Apache Tomcat
- MariaDB
- Memcached
- RabbitMQ
- Git and GitHub

5. Work Performed

- Set up the local environment using Vagrant and VirtualBox.
- Created and managed five Linux virtual machines.
- Configured the individual services on their respective machines.
- Set up hostnames and private network communication.
- Checked connectivity between the virtual machines.
- Worked on application deployment and verified that the website was accessible.
- Troubleshot connectivity and application access issues during setup.

6. Project Objective

The main objective was to understand how a multi-tier Java application works and how its different components communicate with each other in a distributed environment.

The main objective was to understand how a multi-tier Java application works and how its different components communicate with each other in a distributed environment.
