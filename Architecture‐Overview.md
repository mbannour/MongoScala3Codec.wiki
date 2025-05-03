# Architecture Overview

Welcome to the **MongoScala3Codec** Architecture Overview! This page gives you a high-level understanding of how the library works under the hood, how its modules interact, and how it leverages Scala 3 macros to generate MongoDB BSON codecs.

---

## 🏗️ High-Level Design

MongoScala3Codec is designed around three main goals:

✅ **Compile-Time Safety** — Use Scala 3 macros to inspect your case classes at compile time, ensuring only valid types get codecs.

✅ **Minimal Boilerplate** — Automatically generate BSON `Codec` and `CodecProvider` instances for your models without needing manual configuration.

✅ **Plug-and-Play Integration** — Seamlessly integrate with the official MongoDB Scala Driver and MongoDB Scala Streams driver.

---

## 📦 Module Breakdown

### 1️⃣ \*\*Macro Engine (`CaseClassCodecGenerator`)

\*\*
This is the heart of the library. It:

* Examines your Scala case classes at compile time.
* Generates BSON encoders and decoders that respect Scala types, including:

  * Primitives (Int, String, Boolean, etc.)
  * Collections (Seq, List, Map)
  * Optional fields (`Option`) → can either encode `None` as `null` or omit entirely, depending on the macro you call.
  * Custom value classes (via raw codecs).
  * Fields annotated with `@BsonProperty("n")` → maps Scala field names to custom BSON keys.

### 2️⃣ \*\*CodecProvider Macros (`CodecProviderMacro`)

\*\*
Provides two key entry points:

* `createCodecProviderEncodeNone[T]` → generates a `CodecProvider` that **includes** `None` fields as BSON `null`.
* `createCodecProviderIgnoreNone[T]` → generates a `CodecProvider` that **omits** fields when `None`.

Each works by wrapping the generated codec into a MongoDB-compatible `CodecProvider`.

### 3️⃣ \*\*Scala Enumeration Support (`ScalaEnumerationCodecProvider`)

\*\*

* Automatically serializes Scala `Enumeration.Value` fields using their string names.
* Provides a dedicated `CodecProvider` for each `Enumeration` instance.
* Example:

  ```scala
  val priorityEnum = Priority
  val codecProvider = ScalaEnumerationCodecProvider(priorityEnum)
  ```

### 4️⃣ \*\*Registry Assembly (recommended app pattern)

\*\*
While the library **does not itself** include a `DomainCodecs` object, many projects create one as a best practice. This pattern:

* Combines default MongoDB codecs, your generated case-class providers, and any custom/raw codecs you define.
* Exposes ergonomic extension methods on `MongoClient` or `MongoDatabase` for easy attachment, supporting multiple databases with different model sets.

---

## ⚙️ How the Macros Work

### Step 1: Type Inspection

The macro examines the Scala type `T` you pass (usually a case class) to:

* Verify it’s a valid case class.
* Collect all field names, types, and optional annotations (like `@BsonProperty`).

### Step 2: Codec Construction

For each type, the macro generates:

* An encoder → writes a Scala object to BSON.
* A decoder → reads a BSON document back into a Scala object.
* Special handling for:

  * Optional fields (based on encode/ignore `None` behavior).
  * Nested case classes (by recursively pulling codecs from the registry).
  * Enumerations (when registered).

### Step 3: Provider Wrapping

The generated `Codec` is wrapped in a `CodecProvider`, which the MongoDB driver queries at runtime when it needs to serialize/deserialize a type.

### Step 4: Registry Integration

You combine all `CodecProvider`s into a `CodecRegistry`, which you attach to your `MongoDatabase` or `MongoClient`. Once wired, your collections know how to work with your custom types.

---

## 🌟 Highlights

* ✅ Supports `@BsonProperty` for custom BSON field names.
* ✅ Offers both `createCodecProviderEncodeNone` and `createCodecProviderIgnoreNone` for flexible `Option` handling.
* ✅ Includes `ScalaEnumerationCodecProvider` for easy `Enumeration` serialization.
* ✅ Handles deeply nested case classes.
* ✅ Works with both the official Scala MongoDB driver and the MongoDB Scala Streams driver.
* ✅ Fully compile-time safe — any misuse (like a non-case class) triggers a clear compiler error.


