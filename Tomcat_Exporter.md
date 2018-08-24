### Available Metrics.
The following Tomcat related metrics are provided: <br/>

- Thread pool metrics
- Session metrics
- Request processor metrics
- Database connection pool metrics
- Tomcat version info
- Servlet response time metrics
- Database response time metrics

  ![tomcat_exporter](https://raw.githubusercontent.com/wiki/asking28/resource_monitoring/tommy.png)

### Using this library
If Tomcat is running  in the conventional non-embedded setup we recommended to add the following jars to the $CATALINA_BASE/lib directory or another directory on the Tomcat common.loader path. Using the common.loader is important as we need to make sure that all metrics are registered using the same class loader. <br/>

- simpleclient
- simpleclient_common
- simpleclient_servlet
- simpleclient_hotspot
- tomcat_exporter_client <br/>
Next, rename tomcat_exporter_servlet war file to metrics.war and add it to the webapps directory of Tomcat. After restart of tomcat you should be able to access metrics via the /metrics/ endpoint.

### Use below commands at $CATALINA_BASE/lib to add jar files.
Tomcat Exporter
curl -o simpleclient-0.4.0.jar https://search.maven.org/remotecontent?filepath=io/prometheus/simpleclient/0.4.0/simpleclient-0.4.0.jar <br/>  
curl -o simpleclient_common-0.4.0.jar https://search.maven.org/remotecontent?filepath=io/prometheus/simpleclient_common/0.4.0/simpleclient_common-0.4.0.jar <br/>
curl -o simpleclient_servlet-0.4.0.jar  https://search.maven.org/remotecontent?filepath=io/prometheus/simpleclient_servlet/0.4.0/simpleclient_servlet-0.4.0.jar <br/>
curl -o simpleclient_hotspot-0.4.0.jar https://search.maven.org/remotecontent?filepath=io/prometheus/simpleclient_hotspot/0.4.0/simpleclient_hotspot-0.4.0.jar <br/>
curl -o tomcat_exporter_client-0.0.6.jar https://search.maven.org/remotecontent?filepath=nl/nlighten/tomcat_exporter_client/0.0.6/tomcat_exporter_client-0.0.6.jar <br/>

### Link to War file to be added at  $CATALINA_BASE/web_apps
Rename it to metrics.war. <br/>
https://search.maven.org/#search%7Cga%7C1%7Ca%3A%22tomcat_exporter_servlet%22

### Source- 
https://github.com/nlighten/tomcat_exporter
