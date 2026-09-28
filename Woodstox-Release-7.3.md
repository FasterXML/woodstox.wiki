Woodstox 7.3 is a minor version update over 7.0 and follows Semantic Versioning rules

## Compatibility

Minimum JDK requirement is JDK 8 (Java 8).

## Releases

### 7.3.0 (not yet released)

* [#305](../pull/305): Fix XML 1.1 Restricted Character Validation for Reader Inputs
* [#327](../issues/327): Shared symbol table doesn't learn new names when a reader's addition triggers rehash
* [#330](../issues/330): XXE: MSV schema factories resolve external entities when loading schema documents
* [#331](../pull/331): Update to `stax2-api` 4.3.1
* [#333](../pull/333): Defer URL construction for system id of `Source` input in `WstxInputFactory`
* [#334](../issues/334): `BufferingXmlWriter.writeCData(char[], off, len)` misses `]]>` when `off > 0`
* [#336](../issues/336): `MergedReader`: single char `read()` truncates chars above U+00FF
* [#341](../issues/341): Performance: Speed up text scanning in `BasicStreamReader` with branch-less special char check
