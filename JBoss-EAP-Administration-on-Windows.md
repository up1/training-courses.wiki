# Course :: JBoss EAP Administration on Windows
* 2 days

## Software requirements
* JBoss EAP https://developers.redhat.com/products/eap/download
* JBoss WildFly https://www.wildfly.org/downloads/
* JDK 17+ https://www.oracle.com/java/technologies/javase/jdk17-archive-downloads.html
* VS Code https://code.visualstudio.com/

## Outline

### Day 1
* Module 1: Architecture & Windows Installation
  * JBoss EAP Overview
    *  Understand the WildFly core, subsystems, modules, and directory structure (bin, standalone, domain, modules)
  * Setup and configurations
    * Java
    * Install JBoss EAP
    * Windows Service Configuration
* Module 2: Standalone Server Configuration
  * Standalone Architecture
    * standalone.xml, standalone-ha.xml, standalone-full.xml, standalone-full-ha.xml
  * Startup & Shutdown on Windows
  * Management Interfaces
* Module 3: Scripting & Application Deployment
  * Management CLI
  * Batch & Scripted Automation
  * Deploying Applications
    * JAR, WAR, EAR
* Module 4: Managed Domain Configuration
  * Domain Architecture. Distinguish between Domain Controllers, Host Controllers, Server Groups, and individual server instances
  * Configuring Domain Files. Configure domain.xml and host.xml (host-master.xml / host-slave.xml) and launch domains with domain.bat
  * Domain Management. Manage server lifecycles, apply configuration profiles across server groups, and roll out deployments across multiple Windows hosts

### Day 2
* Module 5: Subsystems Administration
  * Datasources & JDBC Drivers
    * Install database drivers as JBoss modules and configure standard and XA datasources with connection pooling
  * Logging Subsystem
    * Configure log levels, periodic rotating file handlers, and formatters for server.log and audit logs
  * Web Subsystem (Undertow)
    * Configure HTTP/HTTPS listeners, virtual hosts, thread pools, and reverse proxy integration (IIS or Apache HTTP Server)
  * Messaging Subsystem (ActiveMQ Artemis)
    * Set up JMS queues, topics, connection factories, and persistence stores
* Module 6: Security & JVM Tuning
  * Management & Application Security
    * Configure Role-Based Access Control (RBAC), 
    * Elytron security domains
    * Password vaults for masking sensitive strings
  * SSL/TLS Configuration
    * Generate Java KeyStores (keytool.exe) and secure both the Management Console and application endpoints over HTTPS
  * JVM Tuning on Windows
    * Configure heap sizes (-Xms, -Xmx)
    * Garbage Collection (G1GC)
    * JVM flags inside standalone.conf.bat or domain.conf.bat
* Module 7: Clustering & Troubleshooting
  * High Availability & Clustering
    * Configure JGroups discovery protocols and Infinispan distributed caching for session replication
  * Diagnostics & Maintenance
    * Generate thread dumps and heap dumps on Windows (jcmd, jstack), troubleshoot boot errors, and apply Red Hat JBoss EAP patches (patch CLI command)
