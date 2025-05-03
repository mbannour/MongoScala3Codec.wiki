# How-To Guides

Welcome to the **MongoScala3Codec How-To Guides**! This page walks you through common real-world tasks step by step, so you can make the most of the library with minimal setup.

---

## 📋 Table of Contents

1. [[Generating Case-Class Codecs](https://chatgpt.com/c/6815d452-9fb0-8000-b5f3-7736d2587c6b?model=gpt-4o#1%EF%B8%8F%E2%83%A3-generating-case-class-codecs)](#1️⃣-generating-case-class-codecs)
2. [[Handling Scala Enumeration Fields](https://chatgpt.com/c/6815d452-9fb0-8000-b5f3-7736d2587c6b?model=gpt-4o#2%EF%B8%8F%E2%83%A3-handling-scala-enumeration-fields)](#2️⃣-handling-scala-enumeration-fields)
3. [[Building a Centralized Codec Registry](https://chatgpt.com/c/6815d452-9fb0-8000-b5f3-7736d2587c6b?model=gpt-4o#3%EF%B8%8F%E2%83%A3-building-a-centralized-codec-registry)](#3️⃣-building-a-centralized-codec-registry)
4. [[Using Custom Value Class Codecs](https://chatgpt.com/c/6815d452-9fb0-8000-b5f3-7736d2587c6b?model=gpt-4o#4%EF%B8%8F%E2%83%A3-using-custom-value-class-codecs)](#4️⃣-using-custom-value-class-codecs)
5. [[Attaching Codecs Across Multiple Databases](https://chatgpt.com/c/6815d452-9fb0-8000-b5f3-7736d2587c6b?model=gpt-4o#5%EF%B8%8F%E2%83%A3-attaching-codecs-across-multiple-databases)](#5️⃣-attaching-codecs-across-multiple-databases)

---

## 1️⃣ Generating Case-Class Codecs

You can generate BSON codecs for your case classes **with or without** encoding `None` fields.

✅ **Include None as null:**

```scala
val provider = CodecProviderMacro.createCodecProviderEncodeNone[Person]
```

✅ **Ignore None entirely:**

```scala
val provider = CodecProviderMacro.createCodecProviderIgnoreNone[Person]
```

Then combine it into your `CodecRegistry`:

```scala
val registry = CodecRegistries.fromProviders(provider)
```

Attach it to your Mongo database:

```scala
val db = client.getDatabase("mydb").withCodecRegistry(registry)
```

---

## 2️⃣ Handling Scala Enumeration Fields

For enums like:

```scala
object Priority extends Enumeration {
  val Low, Medium, High = Value
}
```

Use the built-in helper:

```scala
val enumProvider = ScalaEnumerationCodecProvider(Priority)
val registry = CodecRegistries.fromProviders(enumProvider)
```

This will serialize enums as their string names and deserialize them back safely.

---

## 3️⃣ Building a Centralized Codec Registry

We recommend creating a shared `DomainCodecs` object:

```scala
object DomainCodecs {
  private val providers = Seq(
    CodecProviderMacro.createCodecProviderEncodeNone[Address],
    CodecProviderMacro.createCodecProviderEncodeNone[Person]
  )

  private val rawCodecs = Seq(
    EmployeeId.dealerIdBsonCodec,
    DateField.dateFieldCodec
  )

  val registry: CodecRegistry = CodecRegistries.fromRegistries(
    CodecRegistries.fromProviders(providers*),
    CodecRegistries.fromCodecs(rawCodecs*),
    MongoClient.DEFAULT_CODEC_REGISTRY
  )

  extension (client: MongoClient)
    def getDbWithCodecs(dbName: String): MongoDatabase =
      client.getDatabase(dbName).withCodecRegistry(registry)
}
```

This lets you apply consistent codecs across your app.

---

## 4️⃣ Using Custom Value Class Codecs

For custom wrappers like:

```scala
final case class EmployeeId(value: ObjectId)
```

you must define a manual codec:

```scala
val employeeIdCodec = new Codec[EmployeeId] { ... }
```

Then plug it into your registry:

```scala
CodecRegistries.fromCodecs(employeeIdCodec)
```

---

## 5️⃣ Attaching Codecs Across Multiple Databases

If you operate multiple Mongo databases with different models, create separate registries per domain and apply them:

```scala
val userDb = client.getDatabase("users").withCodecRegistry(UserDomain.registry)
val orderDb = client.getDatabase("orders").withCodecRegistry(OrderDomain.registry)
```

This ensures each database only loads the codecs it needs.