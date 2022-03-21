# Welcome to the <sup>Dragapult</sup> wiki!

Here are installations steps to get you started:

1) Download the [latest release](https://github.com/diareuse/dragapult/releases)
2) Extract the archive so the file structure looks like this:

   ```
   dragapult
   |-> bin
       |-> …
   |-> lib
       |-> …
   ```

   > Take care to not modify any files in the process. You should only rename the topmost directory.

3) Move the `dragapult` directory to:

   - Linux / Mac
     - `/usr/local/opt/dragapult`
   - Windows
     - `C:/Program Files/dragapult`

4) Link the binaries to your path

   - Linux / Mac
     - `ln -s /usr/local/opt/dragapult/bin/dragapult-app /usr/local/bin/dragapult`
   - Windows
     - Follow [any guide](https://lmgtfy.app/?q=add+program+to+windows+path)