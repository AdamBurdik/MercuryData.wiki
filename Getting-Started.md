# Adding dependency
```kotlin
maven { url = uri("https://www.jitpack.io") }

dependencies {
    implementation("com.github.AdamBurdik:MercuryData:api:<version>")
}
```

You will also need to include database module. 
For example redis
```kotlin
implementation("com.github.AdamBurdik:MercuryData:redis:<version>")
```

# Creating storage module

Before creating database, we need to define storage module. 

For this example we will be using redis as backend database.

```java
RedisStoreModule storeModule = new RedisStoreModule("localhost", 6379);
```

# Creating database

Using storage module, we can create out database.
```java
MercuryDatabase database = MercuryDatabase.create(storeModule);
```
