# Sakai 11 quick start source install


## Software prerequisites
* [Git](https://git-scm.com/)
* [Apache Maven 3](https://maven.apache.org/)
* [Java 1.8 (development kit to build from source)](http://www.oracle.com/technetwork/java/javase/overview/index.html)
* [Apache Tomcat 8](http://tomcat.apache.org/)
* [MySQL 5 (Sakai also works with Oracle)](http://www.mysql.com/)
* [MySQL JDBC jar (or Oracle connector jar as appropriate)](https://dev.mysql.com/downloads/connector/j/)

Important notes: For your first installation, keep it simple and use versions of these software packages as close as possible to the version used to build our [nightly qa servers](http://nightly2.sakaiproject.org). 

Currently our [nightly 11 and 12 qa servers](http://nightly2.sakaiproject.org) are using:
* Maven 3.2.3
* Java 1.8.0_77
* Tomcat 8.0.32
* MySQL 5.6.27
* MySQL JDBC jar 5.0.8

There is a [known issue with using a later Tomcat version](https://jira.sakaiproject.org/browse/SAK-31608).
MariaDB connector tends not to work when paired with MySQL. 

## Set Environment variables
For *NIX one typically modifies a startup file like ~/.bash_login. Mac standard is .bash_profile. 
For Windows typically in Control Panel -> System -> Advanced -> Environment variables.

Set JAVA_HOME, MAVEN_HOME, and CATALINA_HOME (for Tomcat).

Add JAVA_HOME/bin, MAVEN_HOME/bin, and CATALINA_HOME/bin to PATH. 

Set MAVEN_OPTS. Feel free to allocate more memory to Maven, but not any less.


| Variable        | *Nix/Mac  | Windows |
| ------------- |:-------------:| :-----:|
| JAVA_HOME      |  export JAVA_HOME=path-to-java | JAVA_HOME=path-to-java |
| MAVEN_HOME      |  export MAVEN_HOME=path-to-maven | MAVEN_HOME=path-to-maven |
| CATALINA_HOME      |  export CATALINA_HOME=path-to-tomcat | CATALINA_HOME=path-to-tomcat |
| PATH      | export PATH=$PATH:$JAVA_HOME/bin:$MAVEN_HOME/bin:$CATALINA_HOME/bin | ;C:\path-to-java\bin;C:\path-to-maven\bin;C:\path-to-tomcat\bin |
| MAVEN_OPTS | export MAVEN_OPTS='-Xms512m -Xmx1024m -Djava.util.Arrays.useLegacyMergeSort=true' | MAVEN_OPTS='-Xms512m -Xmx1024m -Djava.util.Arrays.useLegacyMergeSort=true' |

## Database Configuration
Create a database to hold Sakai data. Use UTF8 and default collation.

Give it any name you wish. Grant privileges to a user account. Give the user account any name you wish. In this example we will name the database, sakaidatabase and the user sakaiuser and the password sakaipassword.

    mysql> create database sakaidatabase default character set utf8;
    Query OK, 1 row affected (0.00 sec)

    mysql> grant all on sakaidatabase.* to sakaiuser@'localhost' identified by 'sakaipassword';
    Query OK, 0 rows affected (0.00 sec

    mysql> grant all on sakaidatabase.* to sakaiuser@'127.0.0.1' identified by 'sakaipassword';
    Query OK, 0 rows affected (0.00 sec)

    mysql> flush privileges;
    Query OK, 0 rows affected (0.00 sec)

mysql> quit


## Tomcat Configuration
Copy your MySQL jdbc connector into CATALINA_HOME/lib directory
Setenv.sh
sakai.properties
MySQL jdbc connector
Context.xml


