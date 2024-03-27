Woodstox 6.6 is a minor version update over 6.5 with same compatibility (meaning: full API compatibility with 5.x) and baseline JDK requirements.

## Compatibility

No changes since 6.5

## Releases

### 6.6.2 (26-Mar-2024)

* [#200](../issues/200): Fix shading of `isorelax` dependency (and other msv-core components)

### 6.6.1 (26-Feb-2024)

* [#193](../issues/193): Module `com.ctc.wstx` does not read a module that exports `com.ctc.wstx.shaded.msv.org_isorelax.verifier`

### 6.6.0 (15-Jan-2024)

* [#67](../issues/67): Wrong line for XML event location in elements following DTD
* [#165](../issues/165): Add support to optionally allow surrogate pair entities
* [#176](../issues/176): Fix parser when not replacing entities and treating char references as entities
* [#182](../issues/182):  Update `msv-core` dependency to `2022.7`
* Update `stax2-api` dependency to 4.2.2
