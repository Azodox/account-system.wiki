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

### Getting an instance of AccountSystemApi
Everything starts with `AccountSystemApi` class. The first thing you need to do, is to manage to get an instance of this class.\
Here is how :

With Bukkit (Paper, Spigot, etc...), you can simply get the services manager and retrieve an instance like that
```java
var provider = getServer().getServicesManager().getRegistration(AccountSystemApi.class);
if(provider != null){
   var api = provider.getProvider(); //Returns instance of AccountSystemApi
   //Code
}
```

Unfortunately, Velocity doesn't have a services manager, therefore, you can retrieve an instance with singleton, using AccountSystemApiProvider :
```java
var api = AccountSystemApiProvider.getApi();
//CODE
```
*Notice that, using the ServicesManager is highly recommanded. Don't use singleton, if you are able to use the ServicesManager.*

This class, will allow us to access some very important methods such as `getAccountManager`, but will see this later.

### Getting an instance of RankHandler
Another very important class is `RankHandler`, it's part of the only two class you can retrieve with singleton or a ServicesManager.\
You retrieve it, the same as before with `AccountSystemApi`

```java
var provider = getServer().getServicesManager().getRegistration(RankHandler.class);
if(provider != null){
   var rankHandler = provider.getProvider(); //Returns instance of RankHandler
   //Code
}
```
```java
var rankHandler = AccountSystemApiProvider.getRankHandler();
//CODE
```

This class contains method that are related to ranks, for example, if you wanna get the default rank, you will have to retrieve an instance of this class before calling `getDefaultRank` method.