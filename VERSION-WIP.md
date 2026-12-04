# flexmark-java

Release notes of the versions not released yet. On release, a version's notes move to [VERSION.md].

## 0.66.0

* Add: `FlexmarkInfo.getVersion()` answering the version of flexmark-java in use, `null` if it cannot be determined.
* Add: every module ships its version in `META-INF/<groupId>/<artifactId>/version.properties`.
* Add: every JAR's manifest carries `Implementation-Version` and the other default implementation entries.
* Add: the SLF4J API as a dependency of the modules that log. No binding is declared, the embedding application
  provides one.
* Change: about fifty places that caught a throwable and printed its stack trace or swallowed it now log a warning or
  a debug message through SLF4J instead. This includes `ImageUtils` methods answering `null`, invalid formatter tag
  patterns, invalid YouTube URLs and unusable date or time formats in the docx converter.
* Fix: `indexOf` did not find a match ending at the last position of the search window after a false start.
* Fix: case-insensitive `compare` of sequences ordered by the unfolded instead of the folded characters.
* Fix: the column count of a leading indent containing tabs was too large, which widened the indent of fenced code
  blocks in the formatter.
* Fix: the overloads counting matched characters with an end index ignored that end index.
* Fix: `OrderedSet` threw an `IndexOutOfBoundsException` when placing a value beyond its end.
* Fix: carriage returns of CRLF line endings leaked into the output of unresolved reference links and images.
* Change: removed an unreachable catch clause in `HtmlStylerBase`.
* Add: code coverage reports per module and one aggregated report over all modules (JaCoCo).
* Add: tests for `Range`, `SequenceUtils`, `Node`, sparse `OrderedSet`s, the table parsing options, `ListOptions`,
  CRLF line endings and `FlexmarkInfo`, and integration tests running against the core module's JAR.

[VERSION.md]: VERSION.md
