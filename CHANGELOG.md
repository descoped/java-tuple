# Changelog

## 0.1.1

- No change to the library: the code and the API are those of 0.1.0. You don't need to change anything.
- SNAPSHOTs of the next version are now on `https://maven.descoped.io/` (see the
  [README](https://github.com/descoped/java-tuple/blob/master/README.md#install)).
- The compatibility tests now compare against the FoundationDB Java client 8.0.1 (test scope only; it is not a
  dependency of java-tuple).
<!-- Before the release: add "- Built on JDK <java -version, in full>; the class files are Java 17." -->


## 0.1.0

The first release, built on JDK 27; the class files are Java 17.

- Order-preserving binary keys: `Tuple` packs and unpacks tuples byte for byte as the FoundationDB tuple layer does,
  checked against the FoundationDB Java client.
- Time-ordered UUID factories: `UuidV7`, `UuidV7Generator`, `UuidV8Generator` and `TimeUuids`.
- [Guides](https://github.com/descoped/java-tuple/blob/master/docs/README.md) on keys that sort the way they are
  queried, in PostgreSQL 18 and FoundationDB.
