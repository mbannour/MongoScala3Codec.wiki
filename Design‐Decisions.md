# Design Decisions

Welcome to the **MongoScala3Codec Design Decisions** page! This section explains the major architectural choices, trade-offs, and rationales behind the library's design to help you understand why it works the way it does.

---

## 📦 Macro-Based Codec Generation

✅ **Why macros?**

* Compile-time safety: Ensures that only valid Scala 3 case classes can generate codecs.
* Zero runtime reflection: All codec logic is generated at compile time, avoiding slow runtime lookups.
* Minimal boilerplate: You don’t need to manually write encoders/decoders for each case class.

---

## 🎯 Encoding Strategies for Option Fields

✅ **Encode None as null**

* Useful when you want MongoDB documents to explicitly show `null` fields.
* Activated using:

  ```scala
  CodecProviderMacro.createCodecProviderEncodeNone[T]
  ```

✅ **Ignore None entirely**

* Useful when you want to omit fields with `None` values from the document.
* Activated using:

  ```scala
  CodecProviderMacro.createCodecProviderIgnoreNone[T]
  ```

This dual approach gives you flexibility based on your domain and storage preferences.

---

## 🏛️ Modular Registry Design

✅ **Why a central DomainCodecs module?**

* Avoids scattering codec definitions across the codebase.
* Provides a single source of truth for all codec configurations.
* Supports attaching codecs easily across multiple databases.

The `DomainCodecs` object provides both a unified `CodecRegistry` and extension methods for ergonomic use.

---

## 🧩 Enumeration Support

✅ **Why provide ScalaEnumerationCodecProvider?**

* Out of the box, MongoDB's Scala driver doesn’t know how to handle Scala `Enumeration.Value` types.
* We provide a ready-to-use provider that encodes enums as their string names and decodes them safely back.

This makes enums first-class citizens in your MongoDB models.

---

## ⚙️ Exposing Only What You Need

✅ **Why is CaseClassCodecGenerator internal?**

* It’s a low-level macro engine meant only for internal use.
* End users interact with higher-level APIs like `CodecProviderMacro` and `ScalaEnumerationCodecProvider` to avoid complexity.

We aim for a clean, simple surface area for end users.
