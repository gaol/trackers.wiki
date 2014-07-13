<pre>
lgao@lgao /softwares/eap6/fortest $ bin/add-user.sh 

What type of user do you wish to add? 
 a) Management User (mgmt-users.properties) 
 b) Application User (application-users.properties)
(a): b

Enter the details of the new user to add.
Using realm 'ApplicationRealm' as discovered from the existing property files.
Username : tracker
Password : 
Re-enter Password : 
What groups do you want this user to belong to? (Please enter a comma separated list, or leave blank for none)[  ]: tracker
About to add user 'tracker' for realm 'ApplicationRealm'
Is this correct yes/no? yes
Added user 'tracker' to file '/softwares/eap6/fortest/standalone/configuration/application-users.properties'
Added user 'tracker' to file '/softwares/eap6/fortest/domain/configuration/application-users.properties'
Added user 'tracker' with groups tracker to file '/softwares/eap6/fortest/standalone/configuration/application-roles.properties'
Added user 'tracker' with groups tracker to file '/softwares/eap6/fortest/domain/configuration/application-roles.properties'
Is this new user going to be used for one AS process to connect to another AS process? 
e.g. for a slave host controller connecting to the master or for a Remoting connection for server to server EJB calls.
yes/no? no
</pre>

> Make sure the groups contains: `tracker`