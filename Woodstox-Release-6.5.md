Woodstox 6.5 is a minor version update over 6.4 with same compatibility (meaning: full API compatibility with 5.x) and baseline JDK requirements.

## Compatibility

This version reverts changes done in 6.3 for improved OSGi integration -- unfortunately change resulted in class loader warnings due to missing enum type: see below issue [#163] for more information.

## Releases

### 6.5.0 (14-Jan-2023)

* [#163](../issues/163): `woodstox-core` 6.3/6.4 javac warning due to unexpected new dependency on `aQute.bnd.annotation.Resolution`
