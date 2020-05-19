### This is a work in progress


Start Solr
`/etc/init.d/solr start`

Start Fedora (runs under Tomcat)
`/etc/init.d/tomcat7 start`

Go to the application directory;
`cd /cul/web/agra-kms.agra.org/rails-app/agra-kms/`

You must be logged in as ec2-user.

Start redis-server and sidekiq
`sh run-jobqueue.sh`

Start rails
`sh run-rails.sh`

