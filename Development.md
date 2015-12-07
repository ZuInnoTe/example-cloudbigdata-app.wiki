# Development requirements
The overall development requires a recent computer or a virtual machine in a cloud environment. Recommended for development are at least 4 cores and at least 4 GB of memory. If you plan to develop real Big Data applications you need more memory and eventually more computer or virtual machines. The operating system should be Linux with a JDK (at least version 8) and a recent version of [Gradle](http://www.gradle.org/docs/current/userguide/userguide_single.html). 
# Get the sources and build
You can checkout the sources from Github using the following command:

git clone https://github.com/ZuInnoTe/example-cloudbigdata-app.git example-cloudbigdata-app

You can build the application by changing to the directory example-cloudbigdata-app and using the following command:

gradle build

# Run build
First you need to define the location of the configuration file. We provide an example configuration file with the source code:
export EXAMPLE_CLOUDBIGDATA_CONF=./doc/examples/config/example-cloudbigdata.conf

You can run the build by using the following command:

gradle bootRun

OR

java -jar build/libs/example-cloudbigdata-app-webinterface-0.2.0.jar

You can then open your browser with the following address: http://localhost:8080/cloudbigdata
You will see some login instructions.

# Tutorials
Find here some tutorials about extending the application
* [[Adding a new web page to the application]]
* [[Adding static content]] (images, javascript, css)
* [[Authentication and Authorization of users]]
* [[Adding a new database object and integrate it into the web application]]
* [[Adding a new OpenID provider to the application]]
* [[Configure a new data base]] (Examples: HBase, MySQL or Spark)
* [[Using the Configuration Manager]]

#Development Conventions
* [[Source Code Comments]]
* [[Class Naming]]
* [[Logging Format]]