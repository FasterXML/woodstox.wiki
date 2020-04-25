Woodstox 6.1 is a minor version update over 6.0 with same compatibility (meaning: full API compatibility with 5.x) and baseline JDK requirements.

The main reason for minor update (over patch) with 6.1.0 is the change to shading of MSV dependency, dropping of unnecessary "textui" package (and more importantly, JDK dependencies it would impose).

## Compatibility

Woodstox 6.0 runs on JDK/JVM 6, but requires JDK 8 to build (to add `module-info.class`)

## Releases

### 6.1.1 (28-Feb-2020)

* [#96](../issues/96): woodstox-core.jar 6.0.2 uses JDK-11 removed internal APIs

### 6.1.0 (27-Feb-2020)

Version not to be used, due to problem with attempted fix for issue [#96] (see above for `6.1.1`)
