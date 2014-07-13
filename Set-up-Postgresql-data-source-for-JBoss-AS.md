Step by Step:

* `wget http://repo1.maven.org/maven2/org/postgresql/postgresql/9.3-1101-jdbc4/postgresql-9.3-1101-jdbc4.jar`

* Create the directory structure like:

<pre>
lgao@lgao /softwares/eap6/fortest $ tree modules/system/layers/base/org/postgresql/main/
modules/system/layers/base/org/postgresql/main/
|-- module.xml
`-- postgresql-9.3-1101-jdbc4.jar

0 directories, 2 files
</pre>

   * Move the downloaded postgresql jdbc driver to that directory.
   * Content of the `module.xml`:

<pre>
<?xml version="1.0" encoding="UTF-8"?>

<module xmlns="urn:jboss:module:1.1" name="org.postgresql">
    <resources>
        <resource-root path="postgresql-9.3-1101-jdbc4.jar"/>
    </resources>
    <dependencies>
        <module name="javax.api"/>
        <module name="javax.transaction.api"/>
    </dependencies>
</module>
</pre>


* Edit `standalone/configuration/standalone.xml`, make sure the datasource subsystem like:

<pre>
       <subsystem xmlns="urn:jboss:domain:datasources:1.1">
            <datasources>
                <datasource jndi-name="java:jboss/datasources/ExampleDS" pool-name="ExampleDS" enabled="true" use-java-context="true">
                    <connection-url>jdbc:h2:mem:test;DB_CLOSE_DELAY=-1;DB_CLOSE_ON_EXIT=FALSE</connection-url>
                    <driver>h2</driver>
                    <security>
                        <user-name>sa</user-name>
                        <password>sa</password>
                    </security>
                </datasource>
                <datasource jndi-name="java:jboss/datasources/TrackerDS" pool-name="TrackerDS" enabled="true" use-java-context="true">
                    <connection-url>jdbc:postgresql://localhost:5432/trackers</connection-url>
                    <driver>postgresql</driver>
                    <security>
                        <user-name>XXXXXX</user-name>
                        <password>XXXXXXX</password>
                    </security>
                </datasource>
                <drivers>
                    <driver name="h2" module="com.h2database.h2">
                        <xa-datasource-class>org.h2.jdbcx.JdbcDataSource</xa-datasource-class>
                    </driver>
                    <driver name="postgresql" module="org.postgresql">
                        <xa-datasource-class>org.postgresql.xa.PGXADataSource</xa-datasource-class>
                    </driver>
                </drivers>
            </datasources>
        </subsystem>
</pre>

> Change the username and password to your own

