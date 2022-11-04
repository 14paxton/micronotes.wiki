# TidBit
## Due to a bug with GraalVM and Java Records it is necessary to include the flag 
```
--report-unsupported-elements-at-runtime when building the native executable. Create the file native-image.properties:
```
at
> src/main/resources/META-INF/native-image/example.micronaut/guide/native-image.properties
```bash
Args = --report-unsupported-elements-at-runtime
```
# Gradle
> The Gradle plugin has a new testNativeImage task that builds the GraalVM Native Image and uses the native application as an embedded 
> server enabling the ability to write native integration tests.


# Resources
## [Micronaut Docs](https://docs.micronaut.io/latest/guide/index.html#graal)
## [Gradle Plugin](https://micronaut-projects.github.io/micronaut-gradle-plugin/latest/#_micronaut_graalvm_plugin)
## [Gradle Plugin Source](https://plugins.gradle.org/plugin/io.micronaut.graalvm)
## [Plugin Config](https://graalvm.github.io/native-build-tools/0.9.13/gradle-plugin.html#configuration-options)
## [Reflection GraalVM Docs](https://www.graalvm.org/22.2/reference-manual/native-image/metadata/)
### [reflect-config.json Graal SourceCode](https://github.com/oracle/graal/blob/master/docs/reference-manual/native-image/Reflection.md)
