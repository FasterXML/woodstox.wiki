## Woodstox configuration basics

Beyond standard Stax and SAX configurability, Woodstox allows much wider variety of configuration. When using Stax API, all configuration uses the same standard Stax API, regardless of whether setting itself is defined as part of Stax:

```java
XMLInputFactory inputF = XMLInputFactory.newFactory();
inputF.setProperty(<property-to-set>, <value>);
XMLOutputFactory outputF = XMLOutputFactory.newFactory();
outputF.setProperty(<property-to-set>, <value>);
```

where `property-to-set` is a `String` with one of pre-defined constant values. Value is often of type `Boolean`, but not always: this depends on configuration setting in question.

These constants can be divided into 3 different groups:

1. Standard Stax properties (see `XMLInputFactory` and `XMLOutputFactory` for constants): implemented by all compliant Stax implementations
2. [Stax2 extension API](https://github.com/FasterXML/stax2-api) (`XMLInputFactory2` and `XMLOutputFactory2`): implemented by all Stax2-compliant parsers (currently this means Woodstox and [Aalto](https://github.com/FasterXML/aalto-xml))
3. Woodstox-specific properties (`WstxInputProperties`, `WstxOutputProperties`), supported only by Woodstox itself

In the following, these categories are described in more detail.

## Standard Stax Properties

Set of standard properties is covered by JDK Javadocs (and I link entries below). Most are `Boolean` valued: I only mention type if it is something different.

`XMLInputFactory` defines a few settings; most important are:
* [IS_COALESCING](http://docs.oracle.com/javase/7/docs/api/javax/xml/stream/XMLInputFactory.html#IS_COALESCING): if enabled, parser will ensure that all adjacent text (“cdata”) segments are combined into a single `CHARACTERS` event. If disabled, text segments may be returned in arbitrary number of events (of type `CHARACTERS` and `CDATA`) — often split at places where entities are used
* [IS_NAMESPACE_AWARE](http://docs.oracle.com/javase/7/docs/api/javax/xml/stream/XMLInputFactory.html#IS_NAMESPACE_AWARE): whether namespace-processing is enabled or not: if disabled, namespace-binding does not occur, and full element/attribute name is reported as “local name” (for example: <xml:space> would have local name of “xml:space”, and no namespace prefix or URI). If enabled, namespace declarations are handled and prefix/namespace binding applied as expected
* [SUPPORT_DTD](http://docs.oracle.com/javase/7/docs/api/javax/xml/stream/XMLInputFactory.html#SUPPORT_DTD): whether DTD subset (definition) processing is enabled or not. If enabled, DTD definitions are read (both internal and external), and parsed entities are expanded. If disabled, internal DTD subset is skipped and external subset is not read.  
NOTE: if disabled, no DTD validation occurs, regardless of other settings
* [IS_VALIDATING](http://docs.oracle.com/javase/7/docs/api/javax/xml/stream/XMLInputFactory.html#IS_VALIDATING): whether DTD validation is enabled or not (note: does not affect XML Schema, Relax NG, or other validation settings).  
NOTE: only takes effects if `SUPPORT_DTD` is also enabled
* [RESOLVER](http://docs.oracle.com/javase/7/docs/api/javax/xml/stream/XMLInputFactory.html#RESOLVER): unlike other options, NOT of type `Boolean` but `XMLResolver`. Allows overriding reading of external DTD subsets (and parsed external entities defined from there), to (for example) add caching, or allow rewriting, replacing or just removing external DTD definitions. Often used for security purposes to just prevent external reads
* [IS_SUPPORTING_EXTERNAL_ENTITIES](http://docs.oracle.com/javase/7/docs/api/javax/xml/stream/XMLInputFactory.html#IS_SUPPORTING_EXTERNAL_ENTITIES): if DTD processing is enabled (see `SUPPORT_DTD`), external entities (references to external resources outside of XML document or DTD subset itself) are recognized and processed. However, their expansion may be disabled if this setting is disabled. This is typically done for security reasons: if XML content comes from untrusted sources, enabling expansion is not a good idea.  
If disabled, entities are only reported as entity references; if enabled, entities are expanded as per XML specification and reported as XML tokens.

`XMLOutputFactory` has only one configuration setting:

* [IS_REPAIRING_NAMESPACES](http://docs.oracle.com/javase/7/docs/api/javax/xml/stream/XMLOutputFactory.html#IS_REPAIRING_NAMESPACES): more properly should be called “automatic namespaces”, enabling of which removes need to declared namespace bindings before use. If enabled, passing of namespace prefixes is optional, and all namespace declarations are automatically written by XMLStreamWriter. If disabled, caller must explicitly write namespace declarations. Note that in latter case it is possible that output is not namespace-compliant in cases where namespace declarations (bindings) are missing or misplaced.

## Stax2 properties

### Another way to configure: profiles

As mentioned earlier, the standard Stax way of configuring anything is through factories, using `setProperty(name, value)` method. This applies to Stax2 as well.

But there is also another mechanism for applying “profiles”: group of settings aimed at setting configuration defaults meant to optimize specific aspect. These methods are named as `configureFor[Goal]`, for example “configureForSpeed”.

`XMLInputFactory2` has following profile-configuration methods:

* [configureForConvenience](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#configureForConvenience()): enable features that should simplify handling: enable coalescing, report all text segments as `CHARACTERS` (and not `CDATA`), enable `P_PRESERVE_LOCATION`
* [configureForLowMemUsage](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#configureForLowMemUsage()): try to reduce amount of memory retained during processing by: disabling coalescing (allows parser to report smaller segments), disable `P_PRESERVE_LOCATION`
* [configureForRoundTripping](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#configureForRoundTripping()): try preserving event information as much as possible such that direct writes would not alter physical aspects of XML — disable coalescing, preserve distinction between `CHARACTERS` and `CDATA`, disable automatic entity expansion (so entities may be written out)
* [configureForSpeed](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#configureForSpeed()): try minimizing performance overhead of options: disable coalescing, disable `P_PRESERVE_LOCATION`; enable `intern()`ing of both element/attribute names and namespace URIs
* [configureForXmlConformance](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#configureForXmlConformance()): enable features required to conform to XML 1.x specification — namespaces, DTD processing

`XMLOutputFactory2` has following profile-configuration methods:

* [configureForRobustness](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLOutputFactory2.html#configureForRobustness()): enable both validation and repairing options to try to ensure that output is valid, even if changes are needed (for example, in rare cases comment contents may need to be split, if caller tries to output sequence of two hyphens; or, for CDATA, two `]` characters)
* [configureForXmlConformance](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLOutputFactory2.html#configureForXmlConformance()): enable all validation options to try to prevent any potential well-formedness problems (f.ex wrt namespace bindings) — but not all repairing options
* [configureForSpeed](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLOutputFactory2.html#configureForSpeed()): optimizes for output performance: will disable validation operations that require scanning over contents; in a way opposite of conformance/robustness profiles.

### Stax2 configuration properties

Use of profiles sets values for multiple properties (sometimes both plain Stax and Stax2 properties). But it is always possible to also set individual properties directly. Let’s have a look at what Stax2-extension properties exist and are supported by Woodstox. Note: most are `Boolean` valued: I only mention type if it is something other than Boolean.

`XMLInputFactory2` specifies following Stax2 properties (along with default values Woodstox uses):

* [P_AUTO_CLOSE_INPUT](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#P_AUTO_CLOSE_INPUT) (default: `false`): if enabled, `XMLStreamReader` will automatically close underlying input source when reader is closed; if disabled will not do so. Stax 1.0 specification mandates that the default behavior is “disabled”, often leading to unintended “dangling” input streams.
* [P_DTD_OVERRIDE](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#P_DTD_OVERRIDE) (default: `null`, value type `DTDValidationSchema`): property that may be set if specific DTD instance is to be used instead of what `DOCTYPE` declaration specifies (if anything).  
NOTE: reading DTDValidationSchema is worth its own article, but basically entry point is `XMLValidationSchemaFactory.newInstance(XMLValidationSchema.SCHEMA_ID_DTD))`
* [P_INTERN_NAMES](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#P_INTERN_NAMES) (default: `true`): Whether element and attribute names (“local name” part) returned will be `String.intern()`‘ed first or not — usually doing so saves memory and helps speed, but occasionally it may be necessary to disable this feature if number of distinct names is unbounded: for example, if names are randomly generated (like UUIDs)
* [P_INTERN_NS_URIS](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#P_INTERN_NS_URIS) (default: `true`): similar to above, but applies to namespace URIs.
* [P_LAZY_PARSING](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#P_LAZY_PARSING) (default: `true`): Controls whether parsing is “lazy” or “eager”: “eager” meaning that each event is completely parsed when `XMLStreamReader.next()` is called; “lazy” that only small part is parsed at that point, and rest is only parsed if and as needed. Benefits of lazy parsing included much faster skipping of unneeded content (esp. textual content, comments and processing instructions); possible downside is that sometimes error reporting may occur later than expected (during actual content access or skipping, that is, when calling `next()` for following event).
* [P_PRESERVE_LOCATION](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#P_PRESERVE_LOCATION) (default: `true`): Controls whether `XMLStreamLocation` information is included in `XMLEvent` instances or not. Disabling this feature reduces memory usage and improves processing speed modestly, but only when using “Event API” (`XMLEventReader`).
* [P_REPORT_CDATA](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#P_REPORT_CDATA) (default: `true`): Whether XML `CDATA` sections are reported as `CDATA` Stax event (`true`) or as general `CHARACTERS` (`false`)
* [P_REPORT_PROLOG_WHITESPACE](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLInputFactory2.html#P_REPORT_PROLOG_WHITESPACE) (default: `false`): When disabled (`false`), white-space outside XML root element is skipped and not reported; only possible `COMMENT`s and `PROCESSING_INSTRUCTION`s are reported. But if enabled, additional `SPACE` events are reported — this is mostly (only) useful if trying to fully replicate document indentation outside of root element

`XMLOutputFactory2` specifies following Stax2 properties:

* [P_ATTR_VALUE_ESCAPER](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLOutputFactory2.html#P_ATTR_VALUE_ESCAPER) (default: `null`, value type `EscapingWriterFactory`): By default, default escaping rules for attribute values: minimal escaping is used. It is possibly to fully customize escaping details, however. Value to assign has to be of type `EscapingWriterFactory` which contains 2 methods for constructing `Writer` used for output. Typically used to extend set of characters that are to be escaped, although may be used for advanced usage such as filtering or even replacing specific contents of attribute values — for example, could be used to obfuscate certain types of ids (credit-card numbers, SSN).
* [P_TEXT_ESCAPER](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLOutputFactory2.html#P_TEXT_ESCAPER) (default: `null`, value type `EscapingWriterFactory`): similar to `P_ATTR_VALUE_ESCAPER` but used for textual segments (“character data”, NOT included `CDATA` segments as they do not allow escaping). Similarly used either for changing escaping details, or for more advanced filtering/modifying textual content to output.
* [P_AUTO_CLOSE_OUTPUT](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLOutputFactory2.html#P_AUTO_CLOSE_OUTPUT) (default: `false`): similar to `P_AUTO_CLOSE_INPUT`, determines whether underlying `OutputStream` or `Writer` is automatically closed when `XMLStreamWriter` is closed — default is `false` due to Stax 1.0 specification mandating this behavior.
* [P_AUTOMATIC_EMPTY_ELEMENTS](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLOutputFactory2.html#P_AUTOMATIC_EMPTY_ELEMENTS) (default: `true`): When a sequence of `START_ELEMENT` and `END_ELEMENT` is output — with possible attributes in-between, but no child elements or textual content, it is possible to output either so-called empty element (like `<element />`) or fully-written out pair (`<element></element>`). If set to `true`, empty element is written; if `false`, separate start/end tags are written.
* [P_AUTOMATIC_NS_PREFIX](http://fasterxml.github.io/stax2-api/javadoc/4.0.0/org/codehaus/stax2/XMLOutputFactory2.html#P_AUTOMATIC_NS_PREFIX) (default: `"wstxns"`): When using “repairing: writer mode in which namespace URIs are automatically bound, namespace prefixes are generated using this String as the beginning, followed by a sequence number to keep prefixes unique.

## And last but not least, Woodstox-specific properties
Now that we have covered 2 out of 3 properties sets, we are almost ready to have a look at the largest set of properties: ones specific (for now) to Woodstox itself. But that’s worth its separate entry. Stay tuned!
