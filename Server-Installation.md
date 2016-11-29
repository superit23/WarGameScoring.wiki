# Setting up Tomcat
WGS-Server has been tested with Apache Tomcat 7.0.47. Simply download the latest Apache Tomcat and extract it to any location. Make sure your JAVA_HOME environment variable is set correctly. Refer to Apache's documentation for more details.

# Installing the web app
On Tomcat start, Tomcat will extract all WARs in its 'webapps'. On servlet startup, Apache Shiro will check the WEB-INF directory of WGS-Server for 'shiro.ini'. This means unless you manually extracted the WAR and inserted a valid 'shiro.ini', Tomcat will fail to start the servlet the first time. At this point, you should configure Shiro and reload the servlet/restart Tomcat.

# Configuring Shiro

To use WarGameScoring/WGS-Server, you'll need to specify a CredentialsMatcher, Realm, and SecurityManager. Here's an example configuration:

    secMan = bb.rackmesa.wargamescoring.ConfigurableSecurityManager
    config = bb.rackmesa.wargamescoring.Configuration

    # If you don't specify a driver, WGS will attempt to register the MySQL JDBC driver.
    driver = com.mysql.cj.jdbc.Driver
    config.jdbcDriver = $driver

    # You can also change other configurations like PBKDF2's or the deposit window.
    #config.pbkdf2Iterations = 4096
    secMan.configuration = $config

    realm = bb.rackmesa.wargamescoring.SimpleDBRealm
    realm.connectionString = jdbc:JDBC_CONNECTION_STRING
    credMatcher = bb.rackmesa.wargamescoring.PBKDF2CredentialsMatcher
    realm.credentialsMatcher = $credMatcher
    secMan.realm = $realm

    # This overrides Shiro's default security manager and is needed if you use ConfigurableSecurityManager.
    secMan.shiroOverride = true;

# Installing the Database
Install the database server of your choice with the server type, database name, user, and password you used in the Shiro configuration. Run the main library (WarGameScoring) from the command-line with the argument "install" to create the tables in the database you specified.


# Default Credentials
The default credentials are

    admin:admin