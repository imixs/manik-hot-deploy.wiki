You can alos use manik-hot-deploy for incremental deployment on WildFly. In differnt to GlassFish the content of an EAR artifact deployed on WildFly will not be automatically extracted. But to use the hot-deploy feature you need an extracted version of your EAR artefact in a folder with the sufix '.ear' with extracted WAR modules.

How to extract a war module in an EAR.

Using maven it is easy to extract web modules (war) in folders and not generate the zipped version of a war file. Therefor simply add the following configuration into your EAR Plugin in pom.xml


`     <unpackTypes>war</unpackTypes>
				</configuration>
			</plugin>`