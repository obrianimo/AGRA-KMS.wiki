### This is a work in progress

Follow to this page to check if the AGRA KMS application and all it's dependencies are running.  All the pieces should start when a server reboots but may be started manually if necessary. For each test run the command shown and the output should be similar to the expected results.

Start by going to the application directory and you must be logged in as ec2-user.

`cd /cul/web/agra-kms.agra.org/rails-app/agra-kms/`


**Test Solr**

run: `ps -ef | grep solr`

expected results:

```tomcat   23399     1  0 May19 ?        00:00:52 /cul/local/jdk1.8.0_74/bin/java -server -Xms512m -Xmx512m -XX:NewRatio=3 -XX:SurvivorRatio=4 -XX:TargetSurvivorRatio=90 -XX:MaxTenuringThreshold=8 -XX:+UseConcMarkSweepGC -XX:+UseParNewGC -XX:ConcGCThreads=4 -XX:ParallelGCThreads=4 -XX:+CMSScavengeBeforeRemark -XX:PretenureSizeThreshold=64m -XX:+UseCMSInitiatingOccupancyOnly -XX:CMSInitiatingOccupancyFraction=50 -XX:CMSMaxAbortablePrecleanTime=6000 -XX:+CMSParallelRemarkEnabled -XX:+ParallelRefProcEnabled -XX:-OmitStackTraceInFastThrow -verbose:gc -XX:+PrintHeapAtGC -XX:+PrintGCDetails -XX:+PrintGCDateStamps -XX:+PrintGCTimeStamps -XX:+PrintTenuringDistribution -XX:+PrintGCApplicationStoppedTime -Xloggc:/cul/app/solr/server/logs/solr_gc.log -XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=9 -XX:GCLogFileSize=20M -Dsolr.log.dir=/cul/app/solr/server/logs -Djetty.port=8983 -DSTOP.PORT=7983 -DSTOP.KEY=solrrocks -Duser.timezone=UTC -Djetty.home=/cul/app/solr/server -Dsolr.solr.home=/cul/app/solr/server/solr -Dsolr.data.home= -Dsolr.install.dir=/cul/app/solr -Dsolr.default.confdir=/cul/app/solr/server/solr/configsets/_default/conf -Xss256k -Dsolr.jetty.https.port=8983 -Dsolr.log.muteconsole -XX:OnOutOfMemoryError=/cul/app/solr/bin/oom_solr.sh 8983 /cul/app/solr/server/logs -jar start.jar --module=http```

**Start Solr**

`/etc/init.d/solr start`

***

**Test Fedora**

Fedora runs under the Tomcat web application server.  Run the following ps command to find the process which is running Tomcat

run: `ps -ef | grep catalina`

expected result:

`tomcat   23684     1  0 May19 ?        00:02:00 /cul/local/jdk1.8.0_74/bin/java -Djava.util.logging.config.file=/cul/app/apache-tomcat/conf/logging.properties -Djava.util.logging.manager=org.apache.juli.ClassLoaderLogManager -Dsun.java2d.opengl=false -Djava.awt.headless=true -Xmx256m -XX:MaxPermSize=256m -server -Xms2g -Xmx3g -Dfile.encoding=UTF-8 -Djava.awt.headless=true -Dfcrepo.modeshape.configuration=classpath:/config/file-simple/repository.json -Dfcrepo.home=/cul/data/fedora -XX:+UseParallelGC -XX:+UseAdaptiveSizePolicy -Dlog4j.configuration=/cul/app/apache-tomcat/lib/log4j.properties -Djava.endorsed.dirs=/cul/app/apache-tomcat/endorsed -classpath /cul/app/apache-tomcat/lib/cul/*:/cul/app/apache-tomcat/bin/bootstrap.jar:/cul/app/apache-tomcat/bin/tomcat-juli.jar -Dcatalina.base=/cul/app/apache-tomcat -Dcatalina.home=/cul/app/apache-tomcat -Djava.io.tmpdir=/cul/app/apache-tomcat/temp org.apache.catalina.startup.Bootstrap start``



**Start Fedora (runs under Tomcat)**
``/etc/init.d/tomcat7 start``

*** 

**Test Redis**
run:
`ps -ef | grep redis`

expected results:

```ec2-user 14828 14736  0 13:07 pts/0    00:00:00 grep --color=auto redis
jaf30    15636     1  0 May19 ?        00:01:50 /usr/local/bin/redis-server 127.0.0.1:6379```


**Start redis-server**
``sh run-redis.sh``

***

**Test Sidekiq**
run: `ps -ef | grep sidekiq`

expected results:

```ec2-user  4300     1 56 13:28 pts/0    00:00:04 sidekiq 5.2.2 agra-kms [0 of 10 busy]```

**Start Sidekiq**

`sh run-sidekiq.sh`

***

**Start rails**

`sh run-rails.sh`

