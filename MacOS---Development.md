# Maven on MacOS
To tell `mvn` which **JDK** to use, you should set `JAVA_HOME` which is done as follows on a MacOS:

Java 8:

    export JAVA_HOME=$(/usr/libexec/java_home -v 1.8)

Java 10:

    export JAVA_HOME=$(/usr/libexec/java_home -v 10)