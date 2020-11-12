Make sure that the version field in the pom.xml is the correct one:

```
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>ch.idsia</groupId>
	<artifactId>crema</artifactId>
	<version>0.1.6-dev-SNAPSHOT</version>

	<name>Credal Model Algorithms</name>
```

Run the following command:

```
mvn clean deploy -Dmaven.test.skip=true
```

## Troubleshooting

You will need to have the environment variable $JAVA_HOME correctly set and maven software installed.






