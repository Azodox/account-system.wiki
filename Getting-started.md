### As dependency

Project is hosted on maven-central, therefore no need to import specific repository.\
Just make sure that you have `mavenCentral()` in your repositories list under Gradle.

Maven
```xml
<dependencies>
    <dependency>
        <groupId>io.github.azodox</groupId>
        <artifactId>accountsystem-api</artifactId>
        <version>0.6.1</version>
    </dependency>
</dependencies>
```
Gradle
```groovy
dependencies {
    compileOnly 'io.github.azodox:accountsystem-paper:0.6.1'
}
```