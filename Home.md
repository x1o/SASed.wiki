## Editor structure

**bold** = MVP. *italic* = editor action.

* Installation utilities
  * Testing utilities
* Help system
  * Search SAS <version> Documentation website on `F1`
* Code editor
  * **Buffer layout**
    * Upon execution, change status to "Running...".  Possibly, list block much like EG does.
    * Run through the code according to the log, highlighting the block being executed?
    * In case of the clean run, change status to "OK."
    * In case of a failure, change status to "ERROR", open the log in another tab (silently / not).  Jump to the first error / warning.
    * In case there's output, open a tab with the corresponding buffer (silently / not).
  * Syntax highlighting
    * Log
    * Typical SAS output (tables, usw)
    * SAS code
  * **Execution results indication**
  * Abbreviation expansion
* Projects mechanism
  * A separate projects plugin?  In a vertical pane, show all "projects" in the projects directory; each project = a list of files used in a sponsor's project, `autoexec.sas`, a link to the project's root on the server.
    * List of files = NERDTree bookmarks?
    * Once "opened", initialize SAS.
    * *Add file to project*.
* **File system navigation**
* **Remote code execution**
  * Modes:
    * Line
      * *Restart session*
    * Mutlitrun
      * *Add this file to mutltirun*
      * *Edit multirun file*
      * *Run multirun* (asynchronously?)
    * [Setup](RemoteExecSetup):
* **Dataset viewing utilities**
  * SAS Universal Viewer + samba
    * Display libraries
      * Standard
      * WORK
      * Project-related
    * Control SUV from the editor
* Hotkeys
  * SAS code:
    * *Execute selection*
    * *Execute last selection*
    * *Execute the whole file*
    * *Execute everything to the beginning of the file*
    * *Select data / proc block*
    * *Move to the next data / proc block*
    * *Open log*
    * *Open output*
  * Log:
    * Jump to the next error / warning
* Artwork

## ToDo
* Analyze EG workflow and note pattern that are to be reimplemented in SASed.