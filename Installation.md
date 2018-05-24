### Install the Oracle JDK

**OpenJDK will not work!** Make sure you are using the Oracle JDK version 9 or 10. To install the Oracle JDK on Linux follow the instructions below.

* Download the Oracle JDK (.tar.gz) from http://www.oracle.com/technetwork/java/javase/downloads/index.html
* Execute the commands below (with your version of Java) in the folder you downloaded the Oracle JDK to.

```
tar -xzvf jdk-10.0.1_linux-x64_bin.tar.gz
mv jdk-10.0.1 /opt/jdk-10.0.1
update-alternatives --install /usr/bin/java java /opt/jdk-10.0.1/bin/java 1
update-alternatives --install /usr/bin/javac javac /opt/jdk-10.0.1/bin/javac 1
update-alternatives --set java /opt/jdk-10.0.1/bin/java
update-alternatives --set javac /opt/jdk-10.0.1/bin/javac
cp /opt/jdk-10.0.1/bin/* /opt/BurpSuitePro/jre/bin
```

Now verify that it's working by executing `java --verison`.

### Verify Burp Suite settings

* Set *Extender* -> *Options* -> *Python Environment* -> *Jython Path* to;
    * ./graphwave/jython/jython-standalone-2.7.0.jar
* Set *Extender* -> *Options* -> *Python Environment* -> *Python Module Folder* to;
    * The Python3 modules folder. This can be found by executing:
    * `python3 -c "import json; print(json.__file__.replace('/json/__init__.py',''))"`

### Loading GraphWave

Use the [guide](https://support.portswigger.net/customer/portal/articles/1965930-how-to-install-an-extension-in-burp-suite) from Burp Suite to install the GraphWave extension.

The file that needs to be loaded is `./extension/Extension.py`.