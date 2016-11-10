# Setting up Tomcat
WGS-Server has been tested with Apache Tomcat 7.0.47. Simply download the latest Apache Tomcat and extract it to any location. Make sure your JAVA_HOME environment variable is set correctly. Refer to Apache's documentation for more details.

# Installing the web app
On Tomcat start, Tomcat will extract all WARs in its 'webapps'. On servlet startup, Apache Shiro will check the WEB-INF directory of WGS-Server for 'shiro.ini'. This means unless you manually extracted the WAR and inserted a valid 'shiro.ini', Tomcat will fail to start the servlet the first time. At this point, you should configure Shiro and reload the servlet/restart Tomcat.

# Configuring Shiro

To use WarGameScoring/WGS-Server, you'll need to specify a CredentialsMatcher, Realm, and SecurityManager. Here's an example configuration:

    credMatcher = bb.rackmesa.wargamescoring.PBKDF2CredentialsMatcher

    realm = bb.rackmesa.wargamescoring.SimpleDBRealm
    realm.connectionString = jdbc:mysql:MYSQL_CONNECTION_STRING_HERE
    realm.credentialsMatcher = $credMatcher
    secMan = org.apache.shiro.mgt.DefaultSecurityManager
    secMan.realm = $realm

    filter = org.apache.shiro.web.filter.authc.PassThruAuthenticationFilter
    filter.loginUrl = /auth/login

# Installing the Database
Install the database server of your choice with the server type, database name, user, and password you used in the Shiro configuration. Run the main library (WarGameScoring) from the command-line with the argument "install" to create the tables in the database you specified.