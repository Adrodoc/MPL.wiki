# Using MPL from the command line

The MPL compiler can not only be used from the GUI of the built in IDE, but also from the command line.
This can be done by running the MPL jar file from the command line with additional arguments:

`java -jar MPL-version.jar <options> <src-file>`

You can for example run `java -jar MPL-version.jar --help` to get more information on the possible options:
```
Usage: java -jar MPL.jar <options> <src-file>
where possible options include:
  -h | --help                                   Print information about the commandline usage
  -c | --option <option1>[,<option2>...]        Specify compiler options; for instance: debug or transmitter
  -o | --output <path>                          Specify an output file (defaults to stdout)
  -t | --type schematic|command|filter          Specify the output type (defaults to structure)
```

## Options

### -c | --option
With this option you can specify additional compiler options. Currently there are three options:
* **debug** - see [[Debugging MPL]]
* **delete-on-uninstall** delete all command blocks after uninstalling
* **transmitter** - this option tells the compiler to use redstone blocks instead of the nbt _auto_

Multiple options are seperated by comma: `java -jar MPL-version.jar -c debug,transmitter`

### -o | --output
With this option you can specify the output file. By default the output will be printed to standard out.

Example: `java -jar MPL-version.jar -o testFile.nbt`

### -t | --type
With this option you can specify the output type. Currently there are four options:
* **structure** - Creates a [structure file](http://minecraft.gamepedia.com/Structure_block_file_format) that can be imported using a [structure block](http://minecraft.gamepedia.com/Structure_Block). This is the default type
* **schematic** - Creates a [schematic file](http://minecraft.gamepedia.com/Schematic_file_format)
* **command** - Creates a command that can be used to generate the structure from a command block
* **filter** - Creates a python file that can be used as an MCEdit filter

Example: `java -jar MPL-version.jar -t command`