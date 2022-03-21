
### `generate.sh`
```bash
# -- Output Dir --
# The utility will generate all resource directories (*.lproj).
#
# Considering we have a project structure of:
# my-ios-project
# my-ios-project/MyProject
# my-ios-project/i18n/generate.sh
# my-ios-project/i18n/keys.csv
#
# You need to set the output dir as "../MyProject/Resources/"
OutputDirectory="../MyProject/Resources/"

./dragapultw generate -i keys.csv -s csv -o $OutputDirectory -t apple
```