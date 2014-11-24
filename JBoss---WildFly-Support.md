You can also use manik-hot-deploy for incremental deployment on WildFly. In differnt to GlassFish the content of an EAR artifact deployed on WildFly will not be automatically extracted. But to use the hot-deploy feature you need an extracted version of your EAR artefact in a folder with the sufix '.ear' with extracted WAR modules.

manik-hot-deploy supports this feature called 'Explode Artifacts'. This option can be selected together with the autodeployment path. 

![](https://raw.githubusercontent.com/rsoika/manik-hot-deploy/master/images/screen06.png)

During autodeployment an extracted (unpacked) version of your artifact will be deployed on WildFly. See the next section for details when working with Maven EAR artifacts.

## How to extract a war module in an EAR
If you deploy an extracted version of your EAR artifact the war modules will be included in packed version. So you need also unpack the war modules to use the hotdeploy feature. 
Using maven it is easy to extract web modules (war) and not generate the zipped version of each module in a war file. Therefor simply add the following configuration into your EAR Plugin in pom.xml

    ....
    <build>
     <plugins>
      <plugin>
       <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-ear-plugin</artifactId>
      <version>2.6</version>
     <configuration>
     <unpackTypes>war</unpackTypes>
        </configuration>
     </plugin>
        
       ...

This will include the unpacked versions for all of your war modules inside your EAR artifact.

See the [user guide](UserGuide) how to configure you project for hotdeployment.


## Caching of static content in WildFly 

In general the hot-deployment of JSF/JSP pages works well in WildFly. But if you change static resources the web container will not reload such content. The reason is that wildfly/undertow is using a buffer cache for caching content, such as static files.  I did not find a solution so far.
See: https://developer.jboss.org/message/911370