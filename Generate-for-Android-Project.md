You only need to add `dragapult` to your gradle files and set it up once. It will automatically generate all resource files in your `build` directory.

### `my-project/build.gradle`

```groovy
buildscript {
    repositories {
        mavenCentral() // mavenLocal() if built locally
    }
    dependencies {
        classpath "io.github.diareuse:dragapult-gradle:1.+"
    }
}
```

### `my-project/app/build.gradle`

```groovy
plugins {
    …
    id "dragapult.i18n"
}

android {
    …
}

dragapult {
    archive {
        url = "" // optional
        downloadDir = project.file("path/to/dir") // optional
    }
    app {
        file = project.file("path/to/file")
        type = "csv"
        output = project.file("path/to/dir") // optional
    }
}
```

---

If you have the need to generate resources before the build you can invoke task `dragapultGenerate` like so:

```bash
./gradlew :app:dragapultGenerate
```

> Note: It will automatically run before each build. This step is only necessary if you need to see the generated resources before that.