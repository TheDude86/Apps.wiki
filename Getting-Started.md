# Adding The Dependency

First thing to do is add the Apps API Dependency:

### Gradle

### Maven
pom.xml
```
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```

Dependency
```
	<dependency>
	    <groupId>com.github.thedude86</groupId>
	    <artifactId>block</artifactId>
	    <version>1.0.7</version>
            <scope>provided</scope>
	</dependency>
```