You can use this handy script for updating keys from a remote Google Docs Spreadsheet. 

> Tip: 
> It is not included in the app itself as this can have devastating consequences on you automated pipeline. Always make sure you're generating from a local copy of a given file, never depend on remote files.

```bash
# -- READ ME --
# The sheet needs to be public for viewing in order to be exported as a CSV without authorization.
# It also needs a sheet named "Keys"

# -- Google Sheet Settings --
GoogleSheetID="<my key>"
GoogleSheet="Keys"

# -- DO NOT MODIFY --
GoogleSpreadsheet="https://docs.google.com/spreadsheets/d/$GoogleSheetID/gviz/tq?tqx=out:csv&sheet=$GoogleSheet"

curl -s -f $GoogleSpreadsheet > keys.csv
```

> Template:
> You can use following [template][template-url] to create your own online sheet. Remember to create a link for public viewing.

[template-url]: https://docs.google.com/spreadsheets/d/1Nftr8fMWnXjfoWCJNLVDdsev-ZMBcxPtDDLfOti6H98/edit?usp=sharing