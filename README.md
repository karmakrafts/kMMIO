# kMMIO

[![](https://git.karmakrafts.dev/kk/kmmio/badges/master/pipeline.svg)](https://git.karmakrafts.dev/kk/kmmio/-/pipelines)
[![](https://img.shields.io/badge/documentation-black?logo=kotlin)](https://docs.karmakrafts.dev/kmmio-core)

![](https://img.shields.io/badge/-JVM-blue?logo=kotlin&labelColor=black)
![](https://img.shields.io/badge/-Android-green?logo=kotlin&labelColor=black)
![](https://img.shields.io/badge/-Native-lightgray?logo=kotlin&labelColor=black)

| Release | Kotlin |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| [![](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Frepo.maven.apache.org%2Fmaven2%2Fdev%2Fkarmakrafts%2Fkmmio%2Fkmmio-core%2Fmaven-metadata.xml)](https://git.karmakrafts.dev/kk/kmmio/-/packages) | [![](https://img.shields.io/badge/2.4.0-blue?logo=kotlin&label=kotlin)](https://kotlinlang.org/) |
| [![](https://img.shields.io/maven-metadata/v?metadataUrl=https%3A%2F%2Fcentral.sonatype.com%2Frepository%2Fmaven-snapshots%2Fdev%2Fkarmakrafts%2Fkmmio%2Fkmmio-core%2Fmaven-metadata.xml)](https://git.karmakrafts.dev/kk/kmmio/-/packages) | [![](https://img.shields.io/badge/2.5.0--RC2-blue?logo=kotlin&label=kotlin)](https://kotlinlang.org/) |

Lightweight memory mapped IO for Kotlin Multiplatform on JVM, Android and native.  
If you need random access on big files, this is the library you're looking for!

This library also comes with [kotlinx.io](https://github.com/Kotlin/kotlinx-io) integration out of the box.

### How to use it

First, add the official Maven Central repository to your settings.gradle.kts:

```kotlin
dependencyResolutionManagement {
    repositories {
        mavenCentral()
    }
}
```

Then add a dependency on the library in your buildscript:

```kotlin
kotlin {
    sourceSets {
        commonMain {
            dependencies {
                implementation("dev.karmakrafts.kmmio:kmmio-core:<version>")
            }
        }
    }
}
```

### Code example

```kotlin
fun main() {
    VirtualMemory(4096, path).use {
        it.source() // Consume data through a kotlinx.io.Source
        it.sink() // Produce data through a kotlinx.io.Sink
    }
}
```
