The GUI is functional, but the goal was not to provide an enhanced user experience. However, thanks to the templating engine and the possibility to use CSS,HTML5, JavaScript without any hassle, you can easily adapt it for your application.

== Starting the Cloud-backend Application ==
We started the application according the [[Development|development]] instructions. This will start the application in development/test mode using spring boot. It features an internal Tomcat server, LDAP server loaded with some example [https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/src/main/resources/example.ldif  entries] and an internal in-memory database for storing master data objects. We preloaded the database with 5 master data customer objects. You can add/remove/edit them via the GUI, but after the server is shutdown any changes are lost. Of course, during [[Operations|operations]] you can add a real database and persist them without any problems. 

You should see in the terminal the following messages. They show that the application has been successfully started with spring boot.
[[https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/examplecloudbigdata_springboot.png]]

== Open Web Application in the Browser and Authenticate  ==
Afterwards you should point your browser to http://localhost:8080/cloudbigdata

The following login page will appear.

[[https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/examplecloudbigdata_login.png]]
You can authenticate using any of the user defined in the example LDAP file or you can authenticate using any OpenID provider (see next screenshot for an example with Google OpenID). At the moment, the focus of the application is not yet authorization so they can see everything once successfully authenticated.

[[https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/examplecloudbigdata_openidauth.png]]


Upon successful authentication, they will see the following main page.
[[https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/examplecloudbigdata_main.png]]
On the left, you will see a menu with demonstrations. It is a template and needs only be defined once not for every page.

== Web Application Demonstration ==
You have at the moment the following demonstrations:
* WebSocket/Sock.js/Stomp/Messaging-Bus: This is a simple [http://en.wikipedia.org/wiki/Websockets websocket] demonstration that connects to the application and can send messages to other instances of the application (e.g. by other users or other applications) via a messaging bus. Hence, it can scale to a large number of different message providers and consumers
* JPA Demo: This is a simple [http://en.wikipedia.org/wiki/Java_Persistence_API JPA] (a Java API for storing master data objects, such as customers, into any database) demonstration. It features [http://www.jtable.org/ jTable] (a Javascript GUI for data) for displaying the data in the table or modifying it. Of course, we use [http://en.wikipedia.org/wiki/Pagination#Pagination_in_Web_content_.28HTML.2C_ASP.2C_PHP.2C_and_others.29 pagination] so that not everything in the database needs to be transferred at once and network as well as database load is reduced.

=== WebSockets and Messaging ===

The following screenshot shows the first demonstration.
[[https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/examplecloudbigdata_ws1.png]]
You can connect to the application via WebSocket. Afterwards you will be able to send a message. An echo of the message from the server is shown after approximately three seconds (see next screenshot).

[[https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/examplecloudbigdata_ws2.png]]

=== Master Data Access ===
The next screenshot shows the second demonstration.

[[https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/examplecloudbigdata_masterdata.png]]

You see a table with master data customer objects. You can add/remove/modify them and they are stored in the in-memory database. The next screenshot shows the dialog for adding a new customer.

[[https://raw.github.com/ZuInnoTe/example-cloudbigdata-app/master/doc/img/demonstration/release0/examplecloudbigdata_masterdata2.png]]
== Logout ==
Of course, you can logout after you played around with the application. Once logged out, you won't be able to see any demonstration until you login again. 

== Further Information ==
Additionally, the application supports the build-in spring-security [http://docs.spring.io/spring-security/site/docs/3.2.0.CI-SNAPSHOT/reference/html/csrf.html CSFR] (Cross Site Request Forgery) protection. This will support you to protect the data of the users of your application.