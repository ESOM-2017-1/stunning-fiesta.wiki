To install Astah use the following steps:

1) Install the Oracle JDK 8.
2) Download the .deb of Astah.
3) Use the command $sudo dpkg -i <PathTo.deb/.deb>.
4) Run $astah-pro.

To install Maven use the following steps:

1) Download Maven using $sudo apt-get install maven.
2) Set the JAVA_HOME using $export JAVA_HOME=jdk-install-dir.
   2.1) If you're having trouble finding where the jdk is installed try using $export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-amd64
3) Add Maven to the PATH with $export PATH=$JAVA_HOME/bin:$PATH.
4) The command $mvn --version should give you information about the Maven installation in your computer. If you configured anything wrong you will get a error message.