# API Reference

Welcome to the **MongoScala3Codec API Reference**! This page documents all the **public classes, objects, and methods** you can use in your projects. Internal components (like `CaseClassCodecGenerator`) are intentionally excluded.

---

## 📦 Public API Surface

### 1️⃣ **`CodecProviderMacro`**

A macro-based utility to generate `CodecProvider`s for your case classes.

✅ **Key methods:**

* `createCodecProviderEncodeNone[T]` → generates a provider **including** `None` fields (as `null`).
* `createCodecProviderIgnoreNone[T]` → generates a provider **omitting** fields that are `None`.

**Example:**

```scala
val provider = CodecProviderMacro.createCodecProviderEncodeNone[Person]
val registry = CodecRegistries.fromProviders(provider)
```

### 2️⃣ **`ScalaEnumerationCodecProvider`**

Provides automatic support for Scala `Enumeration` types.

✅ **Usage:**

```scala
val priorityEnum = Priority
val enumProvider = ScalaEnumerationCodecProvider(priorityEnum)
val registry = CodecRegistries.fromProviders(enumProvider)
```

✅ **Serialization behavior:**

* Encodes `Enumeration.Value` as BSON string (`.toString`)
* Decodes BSON string back to `Enumeration.Value` using `withName`

### 3️⃣ **`CaseClassCodec`** *(optional public surface)*

If you expose this, it lets users directly generate:

* `generateCodecEncodeNone[T]`
* `generateCodecIgnoreNone[T]`

These produce raw `Codec[T]` instances (without wrapping in a `CodecProvider`).

✅ **Usage (advanced):**

```scala
val codec = CaseClassCodec.generateCodecEncodeNone[Person](myRegistry)
```

---

## 🛠️ Utilities and Patterns

### 🔧 **DomainCodecs (recommended app pattern)**

While not part of the core library, you might document how to build a shared `DomainCodecs` object that:

* Assembles all your `CodecProvider`s and raw codecs.
* Provides extension methods like `getDbWithCodecs` for ergonomic wiring.

✅ **Pattern Benefits:**

* Centralized configuration.
* Easy reuse across multiple databases.
* Cleaner app code.

---

## 🔒 Internal Components (For Contributors Only)

🚫 Not part of the public API:

* `CaseClassCodecGenerator`
* `CaseClassBsonWriter`
* `CaseClassFactory`
* Mapper internals (`CaseClassMapper`, etc.)

These are internal and may change without notice.