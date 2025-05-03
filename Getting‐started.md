# Getting Started

> Quickstart guide to installing and using MongoScala3Codec in your Scala 3 project.

---

## 1. Installation

Add the library to your `build.sbt`:

```scala
libraryDependencies += "io.github.mbannour" %% "mongoscala3codec" % "0.0.2"
```

Ensure you’re using **Scala 3.0+**:

```scala
scalaVersion := "3.1.3"
```

---

## 2. Define Your Model

Create a simple case class for which you want BSON serialization:

```scala
import org.bson.types.ObjectId

case class Address(street: String, city: String, zip: Int)
case class Person(
  _id: ObjectId,
  name: String,
  age: Int,
  address: Option[Address]
)
```

---

## 3. Generate & Register Codecs

Instead of configuring codecs in individual companions, centralize all codec providers and raw codecs in one place.

```scala
import org.bson.codecs.configuration.{CodecRegistries, CodecRegistry}
import org.mongodb.scala.MongoClient
import io.github.mbannour.mongo.codecs.CodecProviderMacro

object DomainCodecs {
  // 1. Start with the driver’s default registry
  private val base: CodecRegistry = MongoClient.DEFAULT_CODEC_REGISTRY

  // 2. Macro-generated providers for case classes
  private val providers = Seq(
    CodecProviderMacro.createCodecProviderEncodeNone[Address],
    CodecProviderMacro.createCodecProviderEncodeNone[Person]
  )

  // 3. Custom raw codecs (value classes, date fields, etc.)
  private val rawCodecs = Seq(
    EmployeeId.dealerIdBsonCodec,
    DateField.dateFieldCodec
  )

  /**
   * Unified registry: defaults + case-class providers + raw codecs
   */
  val registry: CodecRegistry = CodecRegistries.fromRegistries(
    base,
    CodecRegistries.fromProviders(providers*),
    CodecRegistries.fromCodecs(rawCodecs*)
  )

  /**
   * Extension method for easy database creation with our codecs
   */
  extension (client: MongoClient)
    def withDomainCodecs(dbName: String) =
      client.getDatabase(dbName).withCodecRegistry(registry)
}
```

This pattern:

1. Registers `Address` and `Person` codecs via macros (omitting `None` fields).
2. Registers any additional raw codecs you have.
3. Leverages an extension method for a concise DSL.

## 4. Attach the Registry & Use the Collection

Attach the Registry & Use the Collection Attach the Registry & Use the Collection Use the Collection

Perform standard operations without extra marshalling boilerplate:

```scala
import org.mongodb.scala.bson.collection.immutable.Document
import com.mongodb.client.model.Filters
import scala.concurrent.ExecutionContext.Implicits.global

val coll = database.getCollection[Person]("people")

// Insert
val alice = Person(ObjectId(), "Alice", 30, Some(Address("1 St", "Town", 12345)))
coll.insertOne(alice).toFuture().foreach(_ => println("Inserted!"))

// Query
coll.find(Filters.equal("name", "Alice")).first().toFuture().foreach { p =>
  println(s"Found: $p")
}
```

---

## 5. Next Steps

* Explore [[How-To Guides](https://chatgpt.com/c/How-To-Guides)](How-To-Guides) for advanced scenarios.
* Learn about [[Handling Scala Enums](https://chatgpt.com/c/How-To-Guides/Enumeration-Support)](How-To-Guides/Enumeration-Support).
* Dive into the [[API Reference](https://chatgpt.com/c/API-Reference)](API-Reference) for customization points.

*Last updated: 2025-05-03*