### This is a work in progress

Follow to this page to check if the AGRA KMS application and all it's dependencies are running.  All the pieces should start when a server reboots but may be started manually if necessary. For each test run the command shown and the output should be similar to the expected results.

Start by going to the application directory and you must be logged in as ec2-user.

`cd /cul/web/agra-kms.agra.org/rails-app/agra-kms/`


**Test Solr**

run: `sudo service solr status`

expected results:

```
Found 1 Solr nodes:

Solr process 11450 running on port 8983
{
  "solr_home":"/cul/app/solr/server/solr",
  "version":"7.1.0 84c90ad2c0218156c840e19a64d72b8a38550659 - ubuntu - 2017-10-13 16:15:59",
  "startTime":"2020-05-19T13:48:59.290Z",
  "uptime":"1 days, 0 hours, 35 minutes, 15 seconds",
  "memory":"101 MB (%20.6) of 490.7 MB"}
```

**Start Solr**

`sudo service solr restart`

***

**Test Fedora**

Fedora runs under the Tomcat web application server.  Run the following ps command to find the process which is running Tomcat

run: `sudo service tomcat status`

expected result:

```
Tomcat is running with pid: 11583.
``` 

**Start Fedora (runs under Tomcat)**

`sudo service tomcat restart`

*** 

**Test Mysqld**

`sudo service mysqld status`

expected result:

```
● mysqld.service - MySQL Server
   Loaded: loaded (/usr/lib/systemd/system/mysqld.service; enabled; vendor preset: disabled)
   Active: active (running) since Mon 2020-05-18 07:36:33 UTC; 2 days ago
     Docs: man:mysqld(8)
           http://dev.mysql.com/doc/refman/en/using-systemd.html
 Main PID: 3637 (mysqld)
   CGroup: /system.slice/mysqld.service
           └─3637 /usr/sbin/mysqld --daemonize --pid-file=/var/run/mysqld/mysqld.pid

May 18 07:36:32 ip-172-31-92-79.ec2.internal systemd[1]: Starting MySQL Server...
May 18 07:36:33 ip-172-31-92-79.ec2.internal systemd[1]: Started MySQL Server.
```

**Start Mysqld**

`sudo service mysqld restart`

***


**Test Redis**
run:
`ps -ef | grep redis`

expected results:

```
ec2-user 14828 14736  0 13:07 pts/0    00:00:00 grep --color=auto redis
jaf30    15636     1  0 May19 ?        00:01:50 /usr/local/bin/redis-server 127.0.0.1:6379
```

**Start redis-server**
`sh run-redis.sh`

***

**Test Sidekiq**

run: `ps -ef | grep sidekiq`

expected results:

```ec2-user  4300     1 56 13:28 pts/0    00:00:04 sidekiq 5.2.2 agra-kms [0 of 10 busy]```

**Start Sidekiq**

`sh run-sidekiq.sh`

***

**Test Application (runs under puma)**

`ps -ef | grep puma`

expected result:

`jaf30    12848     1  0 May19 ?        00:09:53 puma 3.11.4 (tcp://0.0.0.0:3000) [agra-kms]`

**Start rails**

`sh run-rails.sh`

***

**To Stop and Restart the Application**

It might be necessary in some cases to stop and restart the application from the command line, for example, after making a configuration change. Do the following.

1. Get the pid of the puma instance that is running:

`ps -ef | grep puma`

expected result:

`jaf30    12848     1  0 May19 ?        00:09:53 puma 3.11.4 (tcp://0.0.0.0:3000) [agra-kms]`

_Ben's result:_

`ec2-user 10237  9286  0 21:52 pts/0    00:00:00 grep --color=auto puma`

2. Use the "kill" command to stop that pid:

`kill -9 12848`

3. Restart the application:

`sh run-rails.sh`

There have also be incidents when the web server went down but left a process id file in place, which will prevent a restart.

Look at the rails.log file and you may see the following:

```A server is already running. Check /cul/web/agra-kms.agra.org/rails-app/agra-kms/tmp/pids/server.pid.```

Remove that file with the following command:

```sudo rm /cul/web/agra-kms.agra.org/rails-app/agra-kms/tmp/pids/server.pid```

After the file has been removed, restart the application as shown above.