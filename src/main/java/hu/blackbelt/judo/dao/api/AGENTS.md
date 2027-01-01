# AGENTS.md — `src/main/java/hu/blackbelt/judo/dao/api`

Public DAO API: the `DAO` interface, the `Payload` map model and the validation and identifier contracts.

| File | Purpose |
| --- | --- |
| `DAO.java` | `DAO` interface: static features, defaults, range, search, create, update, delete, references and navigation methods, with nested `QueryCustomizer`, `Seek` and `OrderBy` builders. `delete(EClass, Serializable ids)` takes one id, not a collection. |
| `IdentifierProvider.java` | Interface with `get`, `getType` and `getName` for the identifier of a DAO instance. Implementations are not in this directory. |
| `JacksonNullKeySerializer.java` | Package-private Jackson key serializer. Writes a null map key as an empty string. Used by `PayloadImpl.toString`. |
| `Payload.java` | `Payload extends Map<String, Object>`. `asPayload` returns null for null input. `map` overloads build payloads from key-value pairs. `getAs` and `getAsPayload` read typed values. |
| `PayloadImpl.java` | `Payload` backed by a `TreeMap`. Constructor converts nested `Map`s and `Collection`s: lists stay lists, other collections become sets; their elements must be `Map`s or null, else the cast fails. `getAs` throws `IllegalArgumentException` on a type mismatch. `toString` writes pretty JSON. |
| `PayloadValidator.java` | Interface validating a payload, a reference or an attribute. Returns `ValidationResult` collections. |
| `ValidationResult.java` | `@Data` result: `code`, `level` of type `Level` (`ERROR` or `WARNING`), `location`, and `details` map. |
