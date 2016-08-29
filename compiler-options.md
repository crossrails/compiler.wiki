|Usage: ../src/main [file.js|package.json|bower.json] [options]|

### Global options:
| Option | Description | Type | Default |
| --- | --- | --- | --- |
|  -p, --project      |  Path to a xrails.json project config file (or to a directory containing one)  |  string |
|  -l, --logLevel     |  Set the complier log level  |   "debug", "info", "warning", "error" |  "warning" |
|  -h, --help         |  Show help  |  boolean |
|  -v, --version      |  Show version number  |  boolean |
|  --charset          |  The character set of the input files  |  string |  "utf8" |
|  --sourceMap        |  Path to the source map of the input file, defaults to [file.js].map  |  string |
|  --declarationFile  |  Path to a typescript declaration file (.d.ts), defaults to [file.js].d.ts  |  string |
|  --implicitExport   |  Expose all declarations found (by default only those marked with export are exposed)  |  boolean |  |  false |

### Swift options:
| Option | Description | Type | Default |
| --- | --- | --- | --- |
|  --swift                     |  Compile source to swift (enabled automatically if any swift option specified e.g. swift.emit=gen) |
|  --swift.javascriptcore      |  Compile source to use the JavaScriptCore engine under the hood  |
|  --swift.bundleId            |  The id of the bundle containing the JS source file, omit to use the main bundle  |  string |
|  --swift.omitArgumentLabels  |  Prefix all function arguments with _ [boolean] [default: false] |

### Java options:
| Option | Description | Type | Default |
| --- | --- | --- | --- |
|  --java              |  Compile source to java (enabled automatically if any java option specified e.g. java.emit=gen) |
|  --java.nashorn      |  Compile source to use the Nashorn engine under the hood, requires Java SE/EE  |
|  --java.basePackage  |  The base package to root the output structure in  |  string |

### General options:
| Option | Description | Type | Default |
| --- | --- | --- | --- |
|  --emit         |  Emit compiled output, defaults to beside the input files, specify a path to override location [boolean]  |   |  true |
|  --emitJS       |  Copy the input JS file into the compiled output, specify a path to override default location [boolean]  |   |  true |
|  --emitWrapper  |  Copy the JS engine wrapper into the compiled output, specify a path to override default location [boolean]  |   |  true |

### Examples:
| Option | Description |
| --- | --- |
|   ../src/main src.min.js --swift |       Compile to swift, outputting beside original source files |
|   ../src/main src.js --java.emit java |  Compile to java, outputting to a java subdirectory |

General options can be applied globally or to any language or engine, e.g. swift.emit or swift.javascriptcore.emit


