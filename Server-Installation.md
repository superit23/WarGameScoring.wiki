# Setting up Tomcat
WGS-Server has been tested with Apache Tomcat 7.0.47. Simply download the latest Apache Tomcat and extract it to any location. Make sure your JAVA_HOME environment variable is set correctly.

# Installing the web app
On Tomcat start, Tomcat will extract all WARs in its 'webapps'. On servlet startup, Apache Shiro will check the WEB-INF directory of WGS-Server for 'shiro.ini'. This means unless you manually extracted the WAR and inserted a valid 'shiro.ini', Tomcat will fail to start the servlet the first time. At this point, you should configure Shiro and reload the servlet/restart Tomcat.

# Configuring Shiro
