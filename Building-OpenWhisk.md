# Building OpenWhisk

The instructions provided below specify the steps to build Apache OpenWhisk on IBM z Systems for following distributions:
* Ubuntu (16.04)

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building OpenWhisk 

#### 1.1) Install dependencies

* Ubuntu 16.04
```bash
sduo apt-get install openjdk-8-jdk git docker
```
#### 1.2) Download the source code
```bash
git clone https://github.com/apache/incubator-openwhisk.git
```
#### 1.3) Edit the following files
* common/scala/Dockerfile
```diff
  @@ -1,4 +1,4 @@
-FROM buildpack-deps:trusty-curl
+FROM s390x/buildpack-deps:xenial-curl

 ENV DEBIAN_FRONTEND noninteractive

@@ -11,16 +11,18 @@ ENV VERSION 8
 ENV UPDATE 131
 ENV BUILD 11

-ENV JAVA_HOME /usr/lib/jvm/java-${VERSION}-oracle
+ENV JAVA_HOME /usr/lib/jvm/java-8-openjdk-s390x
 ENV JRE_HOME ${JAVA_HOME}/jre

-RUN curl --silent --location --retry 3 --cacert /etc/ssl/certs/GeoTrust_Global_CA.pem \
-  --header "Cookie: oraclelicense=accept-securebackup-cookie;" \
-  http://download.oracle.com/otn-pub/java/jdk/"${VERSION}"u"${UPDATE}"-b"${BUILD}"/d54c1d3a095b4ff2b6607d096fa80163/server-jre-"${VERSION}"u"${UPDATE}"-linux-x64.tar.gz \
-  | tar xz -C /tmp && \
-  mkdir -p /usr/lib/jvm && mv /tmp/jdk1.${VERSION}.0_${UPDATE} "${JAVA_HOME}" && \
-  apt-get autoclean && apt-get --purge -y autoremove && \
-  rm -rf /tmp/* /var/tmp/*
+RUN apt-get update && apt-get install -y openjdk-8-jdk

 RUN update-alternatives --install "/usr/bin/java" "java" "${JRE_HOME}/bin/java" 1 && \
   update-alternatives --install "/usr/bin/javac" "javac" "${JAVA_HOME}/bin/javac" 1 && \
   

```

