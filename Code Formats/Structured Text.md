# Structured Text but git-friendly.

Fortunately, there shouldn't be too much to do to make Structured Text within IEC 61131-3 compatible with git (and similar) version control systems. Structured Text itself is already structured as a block of local, "program" specific variables followed by the code itself. We can readily adopt the format of many common programming languages, with the restriction that all variables must be declared up-front. For this document, I'll adopt the structure of `go`, but the idea will still generalize to any comparable format (as a reminder, the goal of this project is to not create an exact standard, but to try and suggest a possible route to making this viable).

Each exported file will start with a way to define the exact program type the project must create on import. For Structured Text, the file has a header that simply reads `type=structured_text`. Manually editing this line MUST lead to a failed import, as the way Structured Text is exported is not compatible with the way Ladder Logic, Continual Flow Charts, or other formats are exported.

## Variable Declaration

Declaring variables will work similarly to how Structured Text is already formatted, with the possibility of declaring multiple variable names under the same type. The format should also account for the inclusion of variables from global variable lists (if applicable), variables from other programs within the overall project, as well as inputs and outputs defined by network connections, controller I/O, etc.

### Program-Specific Variables

These should be exported in a mostly one-to-one manner as they get declared at the header of the program, with each line corresponding to multiple variables of a given type. For example:

```go
int integer1, integer2, foo, bar;
float32 fizz, bang;
string string1, string2;
```

If, for some reason, a variable needs to be declared with a specific starting value *inside the variable block* instead of within the rest of the program, we can follow a structure similar to below.

```go
int integer3=10, integer4=51;
float32 wibble=5.6; bibble=6.85;
string string3="words";
```

While I personally believe this is an undersirable thing to do, perhaps that's a necessity for you and your project. As such, I might as well try to account for this possibility.

### Importing variables from global lists and other programs

If variables are used from other programs, we should ensure they get declared in the export to be certain. For Structured Text, this is predominately to make it easier to read the exported program in-place, without having to import it to the project.

For importing global variables, there's the choice to just import every single global variable, or import specific ones. To help follow other conventions, we could consider the possibility of using a short name for this specific program - while this could be used to shorten the name of the entire global list for the program, realistically this should be kept for individual variables.

```go
import-list global_variable_list; // This would import the entire list as-is, enabling direct use of the variables.
import-list global_variable_list as global; // This lets us only read variables as 'global.variable_name', so we don't have to type the full global list name each time.
import-list global_variable_list.variable6; // This would represent only importing a specific variable. The type is left defined in the global list.
import-list global_variable_list.variable7 as global.var7; // If we decide to short-name specific variables, the exported code must specify that its external.
```

We can make use of this same convention for importing from other programs as well, specifying the program we pull from as well as any specific variables, to keep access limited to throw errors on file export should one accidentally try to use a variable that hasn't been explicitly declared available.

```go
import-program program_2; // Similar to the global list, this would import every variable from another program.
import-program program_2 as prgm_2; // Also similar to the global list, maybe you want to use a shorthand name.
import-program program_2.variable8; // Imports a specific variable from program_2.
import-program program_2.variable9 as prgm2.var9; // Just as with global lists, we still need to specify in the exported file that it's external to this program.
```

Of note, each `import` call comes with a specific section of what, exactly, is being imported. This is to help improve readability of Structured Text programs, and to ensure a project safely reconstructs Ladder Logic, Continual Flow Charts, and other layouts appropriately, without any potential for error.

### Using variables from device connections (DNP3, Modbus, EtherCAT, and other protocols)

As you may guess by now, we can *also* use the same format for importing variables from global lists and other programs to also define explicit access to outside connections via any network format. This will come with a crucial limitation - the program *must* have access to the entire connection's variable list. Each import must specify the connection type as well as the actual connection's name internal to the project as a whole. Also, we are not allowed to create shorthand names for connections, to avoid creating an alias for a different connection and causing confusion.

```go
import-network dnp3.device1; // Imports a DNP3 connection for device1, whatever it is.
import-network modbus.device2; // Same thing, but for a Modbus connection.
import-network ethercat.bus1; // You get the idea by now.
import-network ethernetip.network2;
```

The intent of using similar formats for each is for ease of use - since we access all of these variables in similar ways, the exported file for version control should reflect that as well.

## The actual Structured Text program

Fortunately for this... whatever it is, Structured Text itself is formatted pretty much exactly as we need it to be without further changes. We don't need to create new formats to store new data, or alter anything about the program itself. The intent of my work here is to ensure that on file import, a progect will automatically recognize the mistmatch between the header `type=structured_text` as well as the formatting of the logic in the program. Similar to how many programming languages are set up, the exported file SHOULD manually declare what functions and function blocks the program has accessed. This is, again, for clarity purposes as well as file reconstruction. This will be most notable for [Code Formats - Ladder Logic](), but adopting the same system for Structured Text will aid in readability.

### Defining access to functions and function blocks

For this, we don't need to get too fancy. We can simply specify, via a similar `import` call, what functions - or function blocks, if supported - any given program has access to.

```go
import-func function1;
import-funcblk function_block2;
```

(I have no idea how to better name these specific `import` calls, particularly `import-funcblk`. There is definitely a better name, I just can't think of one.)

### Formatting the program

Just like pretty much every compiled language that exists, the actual bulk of the program's code will be within a `main` function. Since the program itself doesn't return any values, we'll borrow a common convention where it's defined as `main()`, like below, using curly braces to store the program as written.

```go
main():
{
// Structured Text goes here
}
```

And, well, that's it. Thanks to Structred Text already being written out like any other programming language, there's nothing else to define. Everything defined above is largely done to preserve parity with other ways to write IEC 61131-3, so that outside of the actual logic, the structures, imports, etc. are all handled the same way between methods.
