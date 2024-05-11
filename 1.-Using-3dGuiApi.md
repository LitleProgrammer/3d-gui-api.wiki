# Common build tools: 
### Maven:
``` xml
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>

<dependency>
	<groupId>com.github.LitleProgrammer</groupId>
	<artifactId>3-gui-api</artifactId>
	<version>Tag</version>
</dependency>
```

### Gradle:
```gradle
repositories {
	maven { url 'https://jitpack.io' }
}

dependencies {
	implementation 'com.github.LitleProgrammer:3-gui-api:Tag'
}
```