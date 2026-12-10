# Changelog

## 0.1.1

The same library as 0.1.0: no change to the code or the API, so nothing to do when upgrading.

### Highlights

- SNAPSHOTs of the next version are on `https://maven.descoped.io/`, for trying changes before they are released (see
  the [README](https://github.com/descoped/java-tuple/blob/master/README.md#install)).
- The compatibility tests compare against the FoundationDB Java client 8.0.1 (test scope only; it is not a
  dependency of java-tuple).

## 0.1.0

The first release, built on JDK 27; the class files are Java 17.

- Order-preserving binary keys: `Tuple` packs and unpacks tuples byte for byte as the FoundationDB tuple layer does,
  checked against the FoundationDB Java client.
- Time-ordered UUID factories: `UuidV7`, `UuidV7Generator`, `UuidV8Generator` and `TimeUuids`.
- [Guides](https://github.com/descoped/java-tuple/blob/master/docs/README.md) on keys that sort the way they are
  queried, in PostgreSQL 18 and FoundationDB.
