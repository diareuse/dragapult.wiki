You need a following script in your project repository:

## `update-locale.sh`

```sh
#!/bin/zsh

AndroidModule="app"
GoogleSheetID="<sheet-id>"
GoogleSheet="<sheet-key>"
GoogleSpreadsheet="https://docs.google.com/spreadsheets/d/$GoogleSheetID/gviz/tq?tqx=out:csv&sheet=$GoogleSheet"
OutputDirectoryDebug="../$AndroidModule/build/generated/res/resValues/debug"
OutputDirectoryRelease="../$AndroidModule/build/generated/res/resValues/release"

## Download a CSV
wget -q -O keys.csv -c $GoogleSpreadsheet

## Update generate translation files
zsh dragapultw generate -i keys.csv -s csv -o $OutputDirectoryDebug -t android
zsh dragapultw generate -i keys.csv -s csv -o $OutputDirectoryRelease -t android
```

And after that you need to modify your **root** build.gradle with the following statements:

```groovy
task generateLocalization(type: Exec) {
    workingDir "${projectDir}/localization"
    commandLine 'zsh', 'update-locale.sh'
}

subprojects {
    afterEvaluate {
        if (!plugins.hasPlugin("com.android.application")) {
            return
        }
        tasks.whenTaskAdded { task ->
            if (task.name.startsWith("assemble")) {
                task.dependsOn(generateLocalization)
            }
        }
    }
}
```

> macOS has ZSH as its default shell, for unix based systems you will be required to install the Z shell
> If you encounter such issue on CI's ubuntu, simply run `sudo apt install -y zsh` before running your build

---

Thereafter you can open Gradle tab in IntelliJ/Android Studio and find `generateLocalization` task. Right click it and select `After Sync`. It will automatically generate the resources for your app.