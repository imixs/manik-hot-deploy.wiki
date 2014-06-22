You can also use manik-hot-deploy for incremental deployment on WildFly. In differnt to GlassFish the content of an EAR artifact deployed on WildFly will not be automatically extracted. But to use the hot-deploy feature you need an extracted version of your EAR artefact in a folder with the sufix '.ear' with extracted WAR modules.

## How to extract a war module in an EAR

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


Next you need to rename the target application folder with the sufix '.ear' and copy the folder into the wildfly /deployments/ folder. 

Example:

/my-ear-application.ear/

Finally you need to add an empty file with the name of your ear folder and the sufix '.deploy'

/my-ear-application.ear.deploy

After hat you can use the Manik-HotDeploy feature as described for GlassFish