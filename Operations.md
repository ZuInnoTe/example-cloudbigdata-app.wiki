As part of operating your application, you need to:

* Describe and implement a deployment architecture
* Describe and implement a monitoring and incident process

# Deployment Architecture
The deployment architecture describes how the example application is operated in your production environment serving the customer. For instance, contrary to development and test, you will have a real LDAP-Server with existing users and you may have a load-balancer for your application so that you can offer the desired level of service for your customer.

Our deployment architecture for release 1 will extend the existing architecture by the following components:
* A load-balancer (HAProxy) for the web interface of the application (see next entry).
* At least two Tomcat Web application server instances with session synchronization.
* At least two synchronized LDAP-Server instances (ApacheDS) with real users. There will be two instances for reliability reasons that are load-balanced using Pen. 
* A database for our application connected via [JDBC](http://en.wikipedia.org/wiki/Java_Database_Connectivity). You can use any distributed database so that load between different database instances is balanced.

In future releases, we will describe how we can add and remove dynamically virtual machine instances to deal with unexpected traffic and save cost.

# Monitoring and Incident Process
You should always know the state of your environments, i.e. their memory usage, CPU utilization or any other important system metric. Ideally, you can specify rules so that you can be informed automatically about any abnormal behaviour.

tbd

# Tutorials
* [[Configure Application]]
* Configure databases
 * [[Configure MySQL]]
 * [[Configure Hadoop/HBase]]
* Configure LDAP
 * [[Add a new enterprise]]
 * [[Add a new application]]
 * [[Add a new user group]]
 * [[Add a new user]]