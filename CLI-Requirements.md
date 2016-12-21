# Feature: Command Line Import/Export #

Issue Link: [[#4|https://github.com/MeditationEnthusiasts/MeditationLogger/issues/4]]

## Overview ##

A command line interface will be useful if a user wishes to import, export, or sync their logbook automatically.  They can do this by Window's task scheduler, or Linux's Cron.  The user may wish to back up their logbook, or export it so they can display it on a website or something similar.

## Implementation Notes ##

The commands are as follow:

**Import a file:**
 * _MedEnthLogsCli.exe import fileToImport_

**Export a file:**
 * _MedEnthLogsCli.exe export fileToExport_

**Sync databases:**
 * _MedEnthLogsCli.exe sync fileToSync.mlg_

**Show Version:**
 * _MedEnthLogsCli.exe --version_
 * _MedEnthLogsCli.exe -v_

**Show Help:**
  * _MedEnthLogsCli.exe --help_
  * _MedEnthLogsCli.exe -h_
  * _MedEnthLogsCli.exe /?_

The extension of the file will determine the format the file will be imported/exported as.  For example, someFile.xml will assumed to be XML, and someOtherFile.json will assumed to be JSON.

If a file does not exist, or something goes wrong, the program will print an appropriate error message and abort gracefully and return a non-zero number.

If the import/export/sync is successful, the program will return 0.  It will also print "Done!" instead of Unix's nothing.