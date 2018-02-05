This program is for use with Slic3r or standalone.

What to do in Slic3r:
Slic3r  -> Print Settings -> Output options
* Enable Verbose G-Code (!)
* Put full filename to Slic3rPostProcessing.exe in Post-Processing Scripts. Current filename: "...\Slic3rPostProcessing.exe"

Standalone usage: Slic3rPostProcessing.exe [OPTIONS]
Options:
* `-i`, `--input=INPUTFILE`
* `-o`, `--output=OUTPUTFILE`    The OUTPUTFILE filename. Optional. INPUTFILE will get overwritten if OUTPUTFILE is not specified.
* `-r`, `--repprog=PROG`         Report progress ever PROG percentage. Default 5.
* `-t`, `--timestamp=`+ or -     Adds a timestamp to the END of the filename. + or -; Default = -
* `-c`, `--counter=`+ or -       Adds an export-counter to the FRONT of the filename. + or -; Default = +. If the timestamps is set to true, too, then only the counter will be added.
* `-f`, `--formatstamp=FORMAT`   FORMAT of the timestamp. Default: HHmmss-yyyyMMdd
* `-v`, `--verbosity=INT`        Debug message verbosity. Default: 3. 0 = Off. 1 = Error. 2 = Warning. 3 = Info. 4 = Verbose (will output EVER line of GCode! There will be LOTS of output!)
* `-h`, `--help`                 Show this message and exit. Nothing will be done.
* `--resetcounter=VALUE`       Reset export-counter to zero and exit.
