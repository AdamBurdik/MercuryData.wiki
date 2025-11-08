# Entities
We can use codecs to easily store/read data.

Lets define simple data record with codec:
```java
record Data(String name, String lastName, int age) {
    public static final Codec CODEC = StructCodec.struct(
        "name", Codec.STRING, Data::name,
        "last_name", Codec.STRING, Data::lastName,
        "age", Codec.INT, Data::getAge,
        Data::new
    );
}
```

We can store entity in collection by using set method
```java
int userId = 130;
Data data = new Data("John", "Doe", 25);

// Store synchronously
collection.setSync(Key.of(userId), Data.CODEC, data);

// Store asynchronously 
collection.set(Key.of(userId), Data.CODEC, data);
```

we can also read an entity from collection
```java
int userId = 130;

// Get synchronously
Data fetched = collection.getSync(Key.of(userId), Data.CODEC);

// Get asynchronously 
collection.get(Key.of(userId), Data.CODEC)
    .thenAccept(fetched -> {
        // Process data
})
```