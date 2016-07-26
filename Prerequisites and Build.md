# Prerequisites

Only Maven, Java and ATOM are required to build the project : 

* Maven 3.x
* Java JDK : you will need to match your Java JDK version and your Hadoop version. Here is the tested version of JDKs for Hadoop 2.7: http://wiki.apache.org/hadoop/HadoopJavaVersions
* ATOM (see below)


### Include ATOM source files

**Manually**  
Add atom.jar to the project directory once you've pulled it from github.
You can download it [here](http://atom.univ-lille1.fr/atom.zip) : unzip the archive and move the atom.jar to the project directory.


**Automatic include** (not working at the moment, use manual method described just above)  
~~Patch your JDK~~
~~Download the certificat: https://alm.finaxys.com/ALMsite/cacert.alm.finaxys.com.cer~~
~~Add the previous certificat downloaded to your java trust store.~~

```ruby
# sudo keytool -importcert -file cacert.alm.finaxys.com.cer -keystore $JAVA_HOME/jre/lib/security/cacerts -trustcacerts
```

# Build

Run this command in the project directory:

```
mvn clean compile package
```

This will clean the project, build it, executes unit tests and package it.



