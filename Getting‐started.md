# Getting Started

Welcome to **MongoScala3Codec** — this guide will help you set up and use the library step by step, even if you’re a beginner.

---

## 📦 1. Install the Library

In your `build.sbt`:

```scala
libraryDependencies += "io.github.mbannour" %% "mongoscala3codec" % "0.0.2"
```

✅ **Note:** You need **Scala 3.0 or higher**:

```scala
scalaVersion := "3.1.3"
```

---

## 🏗 2. Define Your Models

Create your case classes — for example:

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

## ⚙️ 3. Set Up Codecs

Instead of scattering codec definitions everywhere, let’s **centralize** them in one place.

Create a file like:

```scala
import org.bson.codecs.configuration.{CodecRegistries, CodecRegistry}
import org.mongodb.scala.MongoClient
import io.github.mbannour.mongo.codecs.CodecProviderMacro

object DomainCodecs:

  private val baseRegistry: CodecRegistry = MongoClient.DEFAULT_CODEC_REGISTRY

  private val caseClassProviders = Seq(
    CodecProviderMacro.createCodecProviderEncodeNone[Address],
    CodecProviderMacro.createCodecProviderEncodeNone[Person]
  )

  private val rawCodecs = Seq(
    EmployeeId.dealerIdBsonCodec,
    DateField.dateFieldCodec
  )

  val registry: CodecRegistry = CodecRegistries.fromRegistries(
    baseRegistry,
    CodecRegistries.fromProviders(caseClassProviders*),
    CodecRegistries.fromCodecs(rawCodecs*)
  )

  extension (client: MongoClient)
    def withDomainCodecs(dbName: String) =
      client.getDatabase(dbName).withCodecRegistry(registry)
end DomainCodecs
```

✅ **What this gives you:**

* Ready-to-use codecs for your models.
* Easy-to-attach registry via extension methods.
* Clean separation of codec setup.

---

## 🔌 4. Connect to MongoDB and Use Collections

```scala
import DomainCodecs.*
import org.mongodb.scala.MongoClient
import com.mongodb.client.model.Filters
import scala.concurrent.ExecutionContext.Implicits.global
import org.bson.types.ObjectId

val client   = MongoClient("mongodb://localhost:27017")
val database = client.withDomainCodecs("mydb")
val people   = database.getCollection[Person]("people")

// Insert a document
val alice = Person(ObjectId(), "Alice", 30, Some(Address("1 St", "Town", 12345)))
people.insertOne(alice).toFuture().foreach(_ => println("Inserted!"))

// Query a document
people.find(Filters.equal("name", "Alice")).first().toFuture().foreach { p =>
  println(s"Found: $p")
}
```

✅ **No manual BSON conversion required** — the codecs handle everything!

---

## 🚀 5. What’s Next?

* **[[How-To Guides](https://chatgpt.com/c/How-To-Guides)](How-To-Guides)** → Step-by-step tutorials for advanced use cases.
* **[[Handling Scala Enumerations](https://chatgpt.com/c/How-To-Guides/Enumeration-Support)](How-To-Guides/Enumeration-Support)** → Work with Scala Enums.
* **[[API Reference](https://chatgpt.com/c/API-Reference)](API-Reference)** → See all available classes, methods, and configuration options.

---

## 🔗 Important Notes

✅ **Works with:**

* The MongoDB Scala Driver (`org.mongodb.scala`)
* The MongoDB Scala Reactive Streams Driver (Scala 3 compatible)

✅ **Special Feature:**

* Use `ScalaEnumerationCodecProvider` to easily handle Scala `Enumeration` types:

```scala
val priorityEnumProvider = ScalaEnumerationCodecProvider(Priority)
```

---

If you want, I can also write the **How-To Guides** or **API Reference** wiki pages for you.
Would you like me to prepare those next? Let me know! ✨