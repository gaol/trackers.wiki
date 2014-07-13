Command lists:

`su -`

` yum install postgresql-server -y`

` su - postgres`

`initdb`

`exit`

`service postgresql start`

`systemctl enable postgresql`

`su - postgres`

 // create a postgresql user, which will prompt you to set the password:

`createuser -P -s -e trackers`
 
 // create a database , the owner is 'trackers' just created.

`createdb -O trackers trackers` 

`exit`

 // 2 exists to your normal user

`exit`

`psql -U trackers trackers`

 // import the DDL for trackers project

`\i /sources/trackers/data-service/trackers.sql`