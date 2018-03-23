This documentation was written based on the Ubuntu 16.04 LTS environment.
Installation instructions may differ from OS in OS.

# Java

Java 8 is needed. 
For more details refear to [this document](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-get-on-ubuntu-16-04)

```
$ sudo apt-get update
$ sudo apt-get install default-jre
$ sudo apt-get install default-jdk
$ sudo add-apt-repository ppa:webupd8team/java
$ sudo apt-get install oracle-java8-installer
$ sudo update-alternatives --config java
```

## JAVA_HOME

```
$ sudo nano /etc/environment
```

At the end of this file, add the following line, making sure to replace the highlighted path with your own copied path.

```
JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64/"
```

Save and exit the file, and reload it.

```
$ source /etc/environment
$ echo $JAVA_HOME
```

# Git

## Installing Git with APT

```
$ sudo apt-get update
$ sudo apt-get install git-core
```

## Configuring Git

```
$ git config --global user.name "MY GIT USERNAME"
$ git config --global user.email "MY GIT EMAIL"
```

## View all git settings

```
git config --list
```

should be something like

```
user.name=stefanodp91
user.email=myemail@fakeemail.com
```

# Node.js 

## Install Node.js

```
$ sudo apt-get install curl python-software-properties
$ curl -sL https://deb.nodesource.com/setup_9.x | sudo bash -
$ sudo apt-get install nodejs
```

## Check node.js and npm version

Node 

```
$ npm -v
```

npm

```
$ npm -v
```

# Apache Cordova

## Install Apache Cordova

```
$ sudo npm install -g cordova 
```

# Ionic 

## Install Ionic

```
$ sudo npm install -g ionic 
```

## Check Ionic version

```
$ ionic -v
```

## Test Ionic

If the installation of all previous packages has been successful, you can create a new ionic project as follows:

```
$ ionic start <PROJECT_NAME>
```

Follow the wizard to create your project.

Start the created project

```
$ cd <PROJECT_NAME>
$ npm install 
$ ionic serve
```

# Android

## Download latest android sdk

```
$ cd /opt
$ sudo cp /home/parallels/Desktop/sdk-tools-linux-3859397.zip /opt/
$ unzip sdk-tools-linux-3859397.zip -d /opt/android-sdk/ 
$ cd tools/
$ sudo ./android update sdk --no-ui --filter platform,platform-tools
```

## Set paths

```
$ sudo echo 'export PATH=$PATH:/opt/android-sdk/tools/platform-tools' >> /etc/profile.d/android.sh
$ echo 'export ANDROID_TOOLS=/opt/android-sdk/tools' >> /etc/profile.d/android.sh
$ dpkg --add-architecture i386
$ apt-get update
$ apt-get install -y libc6:i386 libstdc++6:i386 zlib1g:i386
```

## Install sdks

```
$ cd /opt/android-sdk/tools
$ ./android list sdk --all
$ ./android update sdk
$ apt install adb
$ apt-get update
```

## Install build tools 

Install the last build tools version from the shown list 

```
$ tools/bin/sdkmanager
$ ./sdkmanager --list
$ ./sdkmanager  "build-tools;27.0.3"
```


### ANDROID_HOME

```
$ export ANDROID_HOME=/opt/android-sdk/
$ export PATH=$PATH:$ANDROID_HOME/tools
```

## run adb

```
$  adb start-server
```

## check if the device is attached 

```
$ adb devices
```

if some devise is connect to your pc, you will see something like this

```
root@ubuntu:/opt/android-sdk/tools# adb devices
List of devices attached
05a7df5c0a74af63	device
```


## Gradle
download gradle from https://gradle.org/releases/

```
$ mkdir /opt/gradle
$ unzip -d /opt/gradle /home/parallels/Desktop/gradle-4.6-bin.zip
$ ls /opt/gradle/gradle-4.6
$ GRADLE_HOME=/opt/gradle/gradle-4.6/
$ PATH=$PATH:$GRADLE_HOME/bin
$ export GRADLE_HOME
$ export PATH
```

## check Gradle

```
$ gradle -v
```

