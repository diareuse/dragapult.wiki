### `generate.sh`

```bash
# -- Output Dir --
# Considering we have a project structure of:
# my-fe-project/
# my-fe-project/assets
# my-fe-project/i18n/generate.sh
# my-fe-project/i18n/keys.csv
#
# You need to set the output dir as "../assets/"
OutputDirectory="../assets/"

dragapultw generate -i keys.csv -s csv -o $OutputDirectory -t json
```
