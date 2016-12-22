# Command Line Interface #

Meditation Logger has a command line interface.  Imports, Exports, and Syncs can be done over the command line interface.  In addition, basic meditation sessions can also be done over the command line interface.

### Import/Export/Sync

Importing, Exporting, and Syncing can all be done over the command line interface, just like via the GUI.  The CLI allows for automation of importing, exporting, or syncing via Cron Jobs or Windows Tasks. The commands are below:

**Import:**

```
MedEnthLogsCli.exe import path/to/xml/json/or/mlg/file/to/import
```

**Export:**

```
MedEnthLogsCli.exe export path/to/xml/json/or/mlg/file/to/export
```

Note: For export, the file extension (fileName.xml, fileName.json, fileName.mlg) is how the logbook gets exported (as xml, as json, or as mlg).

**Sync:**

```
MedEnthLogsCli.exe sync path/to/mlg/file/to/sync.mlg
```

### Basic Sessions ###

Basic sessions can be done over the command line interface.  Basic sessions are when the meditator hits "start" and sits in meditate as long as they want.  When complete, they hit finish.  The time if recorded and saved in the database.

The command to invoke basic sessions is:

```
MedEnthLogsCli.exe meditate
```

The prompt will then say

```
Press Enter To Begin...
```

When ready, press enter and the timer will start.

The command line will then print:

```
Happy Meditating!  Press Enter when complete...
```

When your session is complete, press the enter key.  You will then be prompted for the technique used, comments to add, and whether or not to save the location.  When adding comments, add a double space to add a new line.  Press enter to submit each prompt.

```
Enter Technique: My Technique.
```

```
Enter Comments: My Comments.  Double space makes a new line.
```

```
Save Location? [y/n]: Y
```

The location will then be saved and the program will exit.

### Other Arguments ###

**Show Help:**

```
MedEnthLogsCli.exe --help
```

```
MedEnthLogsCli.exe -h
```

```
MedEnthLogsCli.exe /?
```

**Show Version:**

```
MedEnthLogsCli.exe --version
```

```
MedEnthLogsCli.exe -v
```

**Show License:**

```
MedEnthLogsCli.exe --license
```

```
MedEnthLogsCli.exe -l
```

**Show Information About External Libraries:**

```
MedEnthLogsCli.exe --external
```

```
MedEnthLogsCli.exe -e
```