### tads3.restartGameRunnerOnT3ImageChanges

Restarts the t3 game image in the interpreter whenever it is recompiled. 

	default: false

### tads3.gameRunnerInterpreter

Runs the game in an command line interpreter if the setting tads3.restartGameRunnerOnT3ImageChanges is enabled. \n(Note: If on windows \"t3run.exe -plain\" can be used if the regular tads3 workbench is installed. 

	default: "frob"

### tads3.maxNumberOfParseWorkerThreads

Set the maximum number of worker threads that takes care of the parsing. An optimal number depends on the hardware. 
 
	default: 6

### tads3.parseOnlyTheWorkspaceFiles

In case working on a slower machine and parsing the library takes way too long time to complete, this option is here to turn off the parsing of library files and only concentrate on the workspace files. (Requires a restart after change.)

	default: false



### tads3.maxNumberOfProblems
	default: 100

Controls the maximum number of problems produced by the server.

### tads3.trace.server

Traces the communication between VS Code and the language server.

	default: "off"

### tads3.compiler.path

Path to the tads3 compiler

	default: "t3make"

### tads3.adv3.library

Path to adv3 library files.

	default: "/usr/local/share/frobtads/tads3/lib/adv3/"

### tads3.adv3Lite.library

Path to adv3Lite library files. 

	default: "/usr/local/share/frobtads/tads3/lib/adv3Lite/"

### tads3.lib

Path the tads3 library files. 

	default: "/usr/local/share/frobtads/tads3/lib/",

### tads3.include

Path the tads3 include files. 

	default: "/usr/local/share/frobtads/tads3/include/",

### tads3.enablePreprocessorCodeLens

Shows preprocessed rows above as CodeLens when they differ from original source code.

	default: false,

### tads3.ifArchiveExtensionURL

Path the ifarchive directory for tads3 contributions

	default: "http://ifarchive.org/if-archive/programming/tads3/library/contributions/",
