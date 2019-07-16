Woodstox 5.3 was released on July 15, 2019.

This is the last minor version before 6.0 (although patches are possible), to clear the way for
6.0 which will include Java 9+ module information.

Following issues were fixed:

* [#58](../issues/58): Reading comment comments after Root Element closed sometimes throws `NullPointerException`
* [#61](../issues/61): Add support for `XMLConstants.FEATURE_SECURE_PROCESSING` via SAX/Stax factories
