# Sakai 11 quick start source install


## Software prerequisites
* Git
* Maven 3
* Java 1.8
* Tomcat 8 
* MySQL 5 (Sakai also works with Oracle)
* MySQL JDBC jar (or Oracle connector jar as appropriate)

Important notes: For your first installation, keep it simple and use versions of these software packages as close as possible to the version used to build our [nightly qa servers](http://nightly2.sakaiproject.org). 

Currently our [nightly 11 and 12 qa servers](http://nightly2.sakaiproject.org) are using:
* Maven 3.2.3
* Java 1.8.0_77
* Tomcat 8.0.32
* MySQL 5.6.27
* MySQL JDBC jar 5.0.8


The nightlies are subject to continuous integration and are the servers that get the most QA attention, for these reasons, that would be a wise place to start. In addition, we have had known problems with more current versions of Tomcat, MySQL, Java, etc. Sometimes newer versions of these software introduce bugs. A current example we are experiencing is with Tomcat... example here.

