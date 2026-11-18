# <span style="color:red">Deprecation notice</span>

KMongo was created in *2016*, when there was no official MongoDB Kotlin driver.

On *June 28, 2023*, a Kotlin driver, whose development I was able to follow,
was [made available by MongoDB](https://www.mongodb.com/docs/drivers/kotlin/coroutine/current/).
Many thanks to the MongoDB team for giving Kotlin the support it deserves!

## Meet KMongo DSL

[KMongo DSL](https://kmongo-dsl.litote.org/) brings the KMongo experience to the official
MongoDB Kotlin drivers (sync and coroutine). It doesn't wrap the driver: it adds
Kotlin extensions on top of it, as KMongo did with the Java driver:

- the type-safe query DSL (`col.findOne(Jedi::name eq "Yoda")`), with optional KSP or KAPT generated property paths
- Mongo shell query strings
- Jackson or kotlinx.serialization mapping, including `Id<T>` typed ids
- the familiar collection extensions (`findOneById`, `save`, `updateOne(entity)`, `ensureIndex`...)

## What should I do?

- **New project**: use the official Kotlin driver, with [KMongo DSL](https://kmongo-dsl.litote.org/quick-start/) if you like the KMongo style.
- **Existing KMongo project**: follow the [migration guide](https://kmongo-dsl.litote.org/migration-kmongo-to-kmongo-dsl/).
  For most projects it's mostly a dependency update.
  The [official MongoDB migration guide](https://www.mongodb.com/docs/drivers/kotlin/coroutine/current/migrate-kmongo/) is also worth reading.

KMongo itself is no longer maintained: **5.12.0 is the last release**.

Source code: [github.com/Litote/kmongo-dsl](https://github.com/Litote/kmongo-dsl)

# ![KMongo logo](assets/images/kmongo.png) **KMongo** - a Kotlin toolkit for Mongo  

```kotlin

data class Jedi(val name: String, val age: Int)

col.insertOne(Jedi("Luke Skywalker", 19)) //java driver method
col.insertOne("{name:'Yoda',age:896}")    //KMongo extension function

//object mapping & mongo shell query format is supported ->
val yoda : Jedi? = col.findOne("{name: {$regex: 'Yo.*'}}")

//type-safe query style is recommended for complex apps ->
val luke = col.aggregate<Jedi>(
            match(Jedi::age lt yoda?.age),
            sample(1)
        ).first()   
```



## Native and Lightweight

KMongo features are available via [Kotlin extensions](https://kotlinlang.org/docs/reference/extensions.html) -
you use transparently [the core MongoDB java driver API](https://docs.mongodb.com/ecosystem/drivers/java/)
(both sync and reactive streams (ie async) drivers are supported)

### With complete reactive streams & async support

You can use extensions for reactive streams style, 
[Kotlin Coroutines](https://kotlinlang.org/docs/reference/coroutines.html),
[Reactor](https://projectreactor.io/)
 or [RxJava2](http://reactivex.io/).

## Built-in Object Mapping

Object oriented programming is usually better - use Objects, not Maps. Powered by the native
[POJO Codec](https://mongodb.github.io/mongo-java-driver/3.5/bson/pojos/), the
[Jackson library](https://github.com/FasterXML/jackson) or
[Kotlinx Serialization](https://github.com/Kotlin/kotlinx.serialization).

## Type-safe queries

Have you already queried an ```Int``` field with a ```String``` value? 
KMongo type-safe query system removes the query type errors.
Provided with an optional annotation processor. 

## Mongo shell queries

You can copy/paste your queries from the Mongo shell in your IDE. Write readable source code!
