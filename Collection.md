# Collection

A Collection groups related entities under a common name.

Each collection contains entities, where:
- Entity is a top level data object.
- Every entity has a unique key in its collection.
- Entities are composed of records and lists.

## Creating a collection
```java
MercuryCollection collection = database.getCollection("users");
```
> This returns an existing collection or creates a new one

---

## Key Concepts
| Term          | Description   
| ------------- | ------------- 
| Collection    | Named container for entities
| Entity        | A single object with a unique key in the collection 
| Key           | Unique identifier for an entity or a record
| Record        | Map of fields
| List          | Ordered sequence