Woodstox 7.2 is a minor version update over 7.0 and follows Semantic Versioning rules

## Compatibility

Minimum JDK requirement is JDK 8 (Java 8).

## Releases

### 7.2.2 (not yet released)

* [#300](../pull/300): Combine surrogate pairs in `BufferingXmlWriter` entity escaping
* [#301](../pull/301): Reject U+00D7 and U+00F7 in `is11NameChar()`
* [#303](../pull/303): Check for `]]>` in content split across input buffer boundary
* [#306](../pull/306): Escape tab, newline and CR in `TextEscaper.writeEscapedAttrValue()`
* [#308](../issues/308): Regression in `NonNsStreamWriter` which causes erroneous `WstxOutputException` ("trying to write attribute '***' twice")
* [#310](../pull/310): Reject xml-decl encoding name not matching EncName
* [#311](../pull/311): Reject/fix comment ending in '-' in byte-backed XML writers
* [#316](../pull/316): Reject U+009F in xml 1.1 unescapable content in `ISOLatin1XmlWriter` (also fix `ISOLatin1XmlWriter` and `AsciiXmlWriter` writing already-flushed output a second time, when a replacing `InvalidCharHandler` is configured)
* [#318](../pull/318): Encode DOCTYPE root name in `EncodingXmlWriter.writeDTD()`
* [#321](../pull/321): Honour `external-parameter-entities` feature in SAX layer

### 7.2.1 (07-Jun-2026)

* [#290](../issues/290): Regression in 7.2.0: `writeRaw()` no longer closing an open start element (from #95) breaks emitting whitespace after start/end tags; reverted #95 so `writeRaw()` again closes an open start element
* [#291](../issues/291): Reject overlong UTF-8 sequences in `UTF8Reader`
* [#292](../issues/292): Text corruption (in element content and attribute values) with `doTreatCharRefsAsEnts` enabled when a character reference is split across the internal input buffer boundary
* [#293](../pull/293): Reject out-of-range code points in `UTF32Reader`
* [#297](../pull/297): NMTOKEN default value validation skips first character
* [#299](../pull/299): NMTOKENS default value validation for single-character tokens

### 7.2.0 (19-May-2026)

* [#12](../issues/12): Improve hashing implementation used for symbol tables for element and attribute names
* [#33](../issues/33): `xml:lang` attribute not handled correctly by `XMLStreamReader2` using DTD validation
* [#91](../issues/91): `getStartLocation()` returns inconsistent system id / offset when reader crosses into or out of an expanded external entity
* [#95](../issues/95): `BaseStreamWriter.writeRaw()` no longer closes an open start element (NOTE: behavior change; existing callers that relied on the auto-close must now emit an empty `writeCharacters("")` or other element-body call before writing post-attribute content with `writeRaw()`)
* [#113](../issues/113): `IllegalStateException` on closing tags; cannot recover from unbalanced close tag when it is not preceded by whitespace
* [#156](../issues/156): Javadoc for `XMLStreamReader.getLocation()` (`BasicStreamReader`) is inconsistent with the implementation; document that Woodstox returns the start-of-event location
* [#162](../issues/162): Add support for `XMLConstants.ACCESS_EXTERNAL_DTD`
* [#179](../issues/179): `WstxValidationException`: Unknown reason (at end element </nl:nillableIntElement>) when validating a document with nillable elements
* [#184](../issues/184): Notations declared in external DTD subsets reported as undefined when referenced from the internal subset
* [#189](../issues/189): 'Undefined ID' not thrown when validating with `SimpleNsStreamWriter`
* [#190](../issues/190): 'Element <root> has no attribute "verbose"' not thrown from `RepairingNsStreamWriter` when validating against a DTD schema
* [#201](../issues/201): `BufferingXmlWriter` does not check for invalid characters in CDATA / COMMENT / PI content
* [#226](../issues/226): `WstxSAXParser` does not inherit `XMLResolver` configuration from underlying `WstxInputFactory`
* [#231](../issues/231): Fix locale-dependent assertion in `TestEntityResolver`
* [#249](../issues/249): Minor performance optimizations
* [#250](../issues/250): Bug in `ValidatingStreamReader.getProcessedDTDSchema()`
* [#251](../issues/251): Update `stax2-api` dependency to 4.3.0
* [#254](../issues/254): Optimize locking on global `InternCache`
* [#266](../issues/266): Convert "new XMLStreamException()" calls with "throwOutputError()" for writers
* [#279](../issues/279): Deprecate unused/unsupported property `WstxInputProperties.P_VALIDATE_TEXT_CHARS`
* [#286](../issues/286): Convert tests from JUnit4 to JUnit5
