# Codecs

Codec is definition of how data should be stored.

## Creation of codec

Lets define simple data record:
```java
record Data(String name, String lastName, int age) {}
```

Now we can create codec for it:
```java
Codec CODEC = StructCodec.struct(
    "name", Codec.STRING, Data::name,
    "last_name", Codec.STRING, Data::lastName,
    "age", Codec.INT, Data::getAge,
    Data::new
);
```
For each field we need to define: name, type and getter

We use built-in codecs for string and integer, to define structure of our data

# Encoding / Decoding
Encoding of data using codecs is done internally.
But we can encode/decode data ourself using codecs.
```java
Data data = new Data("John", "Doe", 25);

// Encoding to GSON JsonElement
JsonElement encoded = CODEC.encode(data);

// Decoding from GSON JsonELement
Data decoded = CODEC.decode(encoded);
```