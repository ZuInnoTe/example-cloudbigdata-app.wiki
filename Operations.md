As part of operating your application, you need to:

* Describe and implement a deployment architecture
* Describe and implement a monitoring and incident process

# Deployment Architecture
The deployment architecture describes how the example application is operated in your production environment serving the customer. For instance, contrary to development and test, you will have a real LDAP-Server with existing users and you may have a load-balancer for your application so that you can offer the desired level of service for your customer.

Our deployment architecture for release 1 will extend the existing architecture by the following components:
* A load-balancer (HAProxy) for the web interface of the application.
* A LDAP-Server (ApacheDS) with real users. There will be two instances for reliability reasons that are load-balanced using Pen.
* A database for our application connected via [JDBC](http://en.wikipedia.org/wiki/Java_Database_Connectivity).

In future releases, we will describe how we can add and remove dynamically virtual machine instances to deal with unexpected traffic and save cost.

# Monitoring and Incident Process
tbd