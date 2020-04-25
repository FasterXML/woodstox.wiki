Woodstox 6.2 is a minor version update over 6.1 with same compatibility (meaning: full API compatibility with 5.x) and baseline JDK requirements.

The main difference to 6.1 is addition of `com.ctc.wstx.msv.W3CMultiSchemaFactory` to support compatibility
with use cases where shading of MSV (introduced in 6.0) caused problems.

## Compatibility

Woodstox 6.0 runs on JDK/JVM 6, but requires JDK 8 to build (to add `module-info.class`)

## Releases

### 6.2.0 (25-Apr-2019)

* [#103](../issues/103): Issue caused by MSV shading
* [#104](../issues/104): `NullPointerException` in `DTDValidator.validateElementEnd()` for element undefined in DTD
* [#105](../issues/105): `W3CSchemaFactory` constructor incorrectly references relaxng

