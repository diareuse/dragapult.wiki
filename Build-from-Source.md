## Utility

After executing the below command, you should see `dragapult-app/distributions/dragapult-app.zip`

```bash
./gradlew assembleOutputs
```

## Gradle Plugin

Giving the Gradle Plugin a spin is a little bit cumbersome and requires a little bit more steps. You should start by
building the plugin:

```bash
./gradlew :dragapult-gradle:assemble
```

After that you should be ready to distribute the plugin to your local maven repository:

```bash
./gradlew :dragapult-gradle:publishToMavenLocal
```

Once uploaded to your local repository, you can add this to your project with the `mavenLocal()`repository.