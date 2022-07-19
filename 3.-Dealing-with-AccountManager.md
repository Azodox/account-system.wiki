Usually, you want to get the account manager of a player. This class manages everything related to player's account (e.g. his rank).\
First of all, to do that, you will need an instance of `AccountSystemApi`, refer to [this](https://github.com/Azodox/account-system/wiki/Getting-started#getting-an-instance-of-accountsystemapi) for more information.

Once you have an instance of it, you will simply call `getAccountManager` method and pass your player as parameter.\
Here is an example
```java
var accountManager = api.getAccountManager(player);
```
Player passed in parameter can technically be of any type but if it's not supported by your platform, it will throw an `java.lang.IllegalArgumentException` in the console.

### Method: getAccount
The method getAccount is provided by the AccountManager you previously got.\
It returns an `AbstractAccount` that allows us to get each information of a player's account.

An example of each field you can retrieve (used version `0.6.1`)
```java
String name = accountManager.getAccount().getName();
String uuid = accountManager.getAccount().getUuid();
double money = accountManager.getAccount().getMoney();
double xp = accountManager.getAccount().getXp();
double points = accountManager.getAccount().getPoints();
double level = accountManager.getAccount().getLevel();
int majorRankId = accountManager.getAccount().getMajorRankId();
List<Integer> ranksIds = accountManager.getAccount().getRanksIds();
long firstConnection = accountManager.getAccount().getFirstConnection();
long lastConnection = accountManager.getAccount().getLastConnection();
long lastDisconnection = accountManager.getAccount().getLastDisconnection();
String lastIp = accountManager.getAccount().getLastIp();
double farmingPoints = accountManager.getAccount().getFarmingPoints();
double farmingPrestige = accountManager.getAccount().getFarmingPrestige();
boolean moderationMode = accountManager.getAccount().isModerationMode();
boolean vanish = accountManager.getAccount().isVanish();
boolean superUser = accountManager.getAccount().isSuperUser();
```

### Modifying these fields.
To modify any field of a player's account, you need to retrieve his query.

#### What is a query?
A query is an interface from [Morphia](https://morphia.dev/landing/index.html). Morphia is an ORM for MongoDB, type of database used by the account system. Learn more about Queries [here](https://morphia.dev/morphia/2.2/queries.html)

Query also allow us to update the account. Once you get it, you can call `update` to change a field of an account.\
Learn more about updates [here](https://morphia.dev/morphia/2.2/updates.html)

#### Example of changing field `vanish`
```java
accountManager.getAccountQuery().update(UpdateOperators.set("vanish", true)).execute();
```
⚠️ Calling `execute` at the end is essential, update won't work if you don't call this method. (yeah I know it's kinda tricky)

`UpdateOperators` contains a lot of interesting methods, such as **inc** to increment a number. I genuinely advise you to take a look at them, they are based on Mongo's update operators, [here](https://www.mongodb.com/docs/manual/reference/operator/update/) is the page from MongoDB's documentation about update operators.

Be careful ⚠️, sometimes a class has been created to manage these fields, for instance you have `RankManager` to manage ranks of a player.