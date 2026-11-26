---
type: Notes
---

# Week 5


To open a file, we use `output_file = fopen("myfile.txt", mode)` where mode is either `"w"` or `"a"`.
- `"w"` is used for writing and if the file exists, then its contents will be deleted
- `"a"` is used to append to then end of the file instead of rewriting it

`fprintf` allows us to specify which stream the output should go to

When program writes to a stream, it first goes to a location in the OS called the file buffer. From there it is sent to the specified destination. This is true also for `printf` statements, which is why we dont use them to debug code bcz if computer loses power in the middle of debugging, we don't know what the output would be.

`int fflush(FILE *stream)` requests OS to wrtie any changes that are in its buffer.


\
For every `fopen`, we must check if the file opened correctly. For ex, if the line is `output_file = fopen("names.txt", "w");`, then if `output_file = NULL`, then the file did not open correctly and we should terminate right there.\
Similarly, for every `fclose`, we must check if the file closed properly. `error = fclose(output_file)` is the command we'll use to close the file and if `error != 0`, then the file did __not__ close.

\
Handle binary files in a similar way as text files.\
To read from a binary file: `output_file = fopen("testing.dat", "rb");`. Use the `"rb"` mode which means, 'read in binary'. Will also use `.dat` format for binary files.

The video says that adding "b" to the mode in fopen is required to open a file for reading and writing bytes. This mode is only require on windows, but it is still good practice to include it even when your code will run only on Linux or Mac.

To write to a binary file: `size_t fwrite(const void *ptr, size_t size, size_t nmemb, FILE *stream);`
- `const void *ptr`: pointer to the data we wanna write to the file
- `size_t size`: size of each element we're writing to the file
- `size_t nmemb`: number of elements we're writing to the file
  - for individual variable, this is 1
  - for an array, this is the number of elements in the array
- `FILE *stream`: pointer to the file to which we'll write. must refer to a stream open in binary mode
- Returns the number of elements successfully written to the file, or 0 on error.

\
To read from a binary file: `size_t fread(void *ptr, size_t size, size_t nmemb, FILE *stream);`
- return the number of elements succesfully read from the file. If the output is 0, then no elements were successfuly read on that call. Means that an error has occurred, or the end of the file has been reached.

Not necessary that we use `fwrite` to write a binary file on one computer and use `fread` to read that file's contents on another computer, bcz different computers store/represent data in diff ways. This is the effect of _endianness_

\
`wav` files store audio in binary format. It has two parts:
- header: 44 bytes of data. contians info abt the `wav` files such as parameters reqd to properly play teh file in a music program
- after header come 1 or more 2 byte values. Each of these 2 byte values are called a sample. Upon creation of a `wav` file, the audio signal is sampled many thousands times per second, and each of those samples are stored in the 2 byte ints.

To read a binary file, we can use `od`
```bash
od -A d -j 44 -t d2 short.wav
```
- `-A d` is used to convert from base 8 to base 10
- `-j 44` skips the first 44 bytes
- `-t d2` specifies that the data is stored in 2 byte values

\
Can also use `fread` and `fwrite` to write/read structs from files.\
Theres nthng new here apart from one thing. In `fread` and `fwrite`, the second command is the size of the thing we're reading/writing and over here we wanna use `sizeof(struct structure)`

\
`int fseek(FILE *stream, long int offset, int whence)`
- `FILE *stream`: stream whose position we'd like the change
- `long int offset`: byte count indicating how much the file position should change
- `int whence`: determines how the second parameter must be interpreted
  - `SEEK_SET`: from teh beginning of the file
  - `SEEK_CUR`: from the current file position
  - `SEEK_END`: from the end of the file

Examples:
- `fseek(my_file, 50, SEEK_SET)`: 50 bytes from the start of the file
- `fseek(my_file, 50, SEEK_END)`: 50 bytes from the end of the file
- `fseek(my_file, 10, SEEK_CUR)`: 10 bytes forward from the current position in the file
- `fseek(my_file, -10, SEEK_CUR)`: 10 bytes backwards from the current position in the file

`fread` and `fwrite` also keep track of position in file to make sure that the program knows where to read from and write to. `fseek` helps us manipulate that position.\
If we try to move forward 50 bytes, while there are only 40 bytes left, then the `fseek` call will succeed, but future `fwrite` and `fread` calls will fail. Thats why we must check for errors in our read and write calls after using `fseek`\
`void rewind(FILE *stream)` is used to go back to the start of the file.

# Week 6
`typedef` and `macros` are used to create aliasis in C programs.
- `typedef`: `typedef unsigned int size_t` makes `size_t` the type of an `unsigned int`. `typedef struct student Student` aliases `Student` to be of type `struc student`. struct names start with small letters and aliases to struct names start with big letters.
  ```C
  struct student {
    char first_name[20];
    char last_name[20];
    int year;
    float gpa;
  }
  typedef struct student Student;
  ```
  Or, we could write this
  ```C
  typedef struct {
    char first_name[20];
    char last_name[20];
    int year;
    float gpa;
  } Student;
  ```
  and they both mean the same thing.
- `macros`: used when we want an alias for smthng other than a type. We'll be using it mainly for creating aliases for constants. Syntax: `#define MAX_NAME_LENGTH 40`. the `#` makes it so that it is evaluated during pre-processing. Pre-processor essentially tells the code to replace every instance of `MAX_NAME_LENGTH` with `40`.\
DONT need `=` or `;` in the syntax. if we were to write `#define MAX_NAME_LENGTH = 40;`, then every instance of `MAX_NAME_LENGTH` would be replaced with `= 40;`\
Can also take parameters: `#define WITH_TAX(x) ((x) * 1.08)`. if it is called like `WITH_TAX(purchase)`, anywhere in the code, then that statement will be replaced with `((purchase) * 1.08)` When using macros like this, we can NOT have any space between the macro name and the opening parentheses

\
Using function pointers we cna treat functions as normal data and use them as parameters for other functions.\
in the example, `void random_init(int *arr, int size)` will be of the type `void (*func_name)(int *, int)`.\
Whenever we're using functions as a parameter for another function, we don't call the function. We just write teh anme of the function. for ex ample `time_sort` is a function that takes an int and function pointer, so it will be called as `time_sort(size, func_name)`, where `func_name` is another function. A function name is treated as a pointer to that function

\
System calls that return an integer wil return `-1` to indicate that an error occured. System calls that return a pointer will return `NULL` to indicate that an error occured.\
A global variable `errno` of type int is used to store the kind of error that has occured. We don't need to know the values because we can use `void perror(const char *s)` to print a message to standard error and prints the error message that corresponds to the current value of `errno`

\
The compiler toolchain:![](CompilerToolchain.png)
source code(.c) $\xrightarrow{\text{compile}}$ assembly(.s) $\xrightarrow{\text{assemble}}$ object file(.o) $\xrightarrow{\text{link}}$ executable(.out) $\xrightarrow{\text{run}}$ executing program\
`gcc` is the command used to compile

Compiler is any program that translates code in one language to another. Typically we think compilers take code in high level language like C and prduce output in a low level language like assembly. 
> `-S` option in `gcc` uses the compiler and gives the output in assembly

Compilers have 3 major phases:
- Front end: translates the source code to a largely language independent, intermediate representation. Abstract Syntax trees are common. ASTs or graph structures represent the code. each node is an element of the program
![](ASTExample.png)
- Middleend: optimizes code. looks for ways to make it run faster.
- Backend: converts the intermediate language into the assembly language of the computer that will run the program.

These phases are only for the compiler. This does not make a `.out` file. Assembler does this job. Can invoke it by using the command `as` (`as helloworld.s -o helloworld.o`) This `.o` file is an object, not an executable.\
Thats taken care of by a `linker` in a process called `linking`. `Linker`'s take one or more compiled and assembled object files (`.o`) and combines them to create an executable (`.out`). The executable is a package that contains all of the instructiosn in the program in addition to a data section containing items like constant strings and links to dynamic libraries. The executable is not portable. Everything from the assembly code to the executable is made for a specific machine. the executables are not only specific to the machine, but also the OS, and even system config. The loader loads the executable to the OS, and thats OS specific too. We also need to worry abt preprocessor which takes care of all the commands with `#` starts as they slightly modify the behavior of the program, what libraries to input and any macros/typedefs.

If we're using `gcc` to compile a file, and that code file requires code form another file, then we need to use `gcc` and compile both files. For ex, if we have `compare.c` that takes code from `sorts.c` and we wanna compile `compare.c`, then we will write `gcc compare.c sorts.c`. doing this causes each file to be compiled and assembled separately, and then they are combined during the linking stage.\
Using `gcc -c _FILENAME_.c` creates `_FILENAME_.o`. Separate compiling can save time if the change is very small and the project is big (if the change affects only two files, and not all the lets say 100 files). Has a drawback tho: it compiles each file separately, so it checks for any mismatch of variables within each file, but doesnt check if they are consistent across _all_ files.\
This is circumvented using header files (`.h`). Header files are like an interface. It describes what functions do, what types they req without defining how they are implemented. The `.h` files are included in the respective `.c` files using `#include "header.h"`. Header files essentially store the variables or things that are common between 2 or more files. Like in our class example, we had a `sorts.c` that had a `bubble_sort`, `selection_sort` and `insertion_sort` and these functions were declared in `sorts.c`. Since both of them use these 3 things in common, we declare these 3 in the header file and then when we try to compile, and if theres any sort of mismatch, the processor is able to pick it up bcz all the instances of these 3 across the two files must match what has been declared in teh header file.\
When we use variable declaration in header files, we need to use the key word `extern` at the start of that line to show that the variable is assigned the value externally. This prevents us from running into a `duplicate symbol` error. Also, we declare the variable and type in the header files, but assign the value in the actual program file.\
`static` key word right before the declaration and assignment of a variable in a program file makes them local. So if mulitple files in our project use the variable name `x` locally in each of the file, then we declare it as `static int x` so that we dont run into the `duplicate symbol` error. However, if `static` keyword is used in the definition of a local variabel ratehr than a global one, then that `static` means that we the variable must keep its value across multiple function executions\
We must also have guards in place, bcz if a header is called multiple times in a file, then we will run into the `dupilcate symbol` error:
- at the start of the file:
  - `#ifndef HEADER-NAME-IN-CAPS_H`: read as 'if not defined'
  - `#define HEADER-NAME-IN-CAPS_H`: here we define the header file
    - when this line is hit, that means that the header file has not been defined, so this definition is executed. Should the file be included again, then at that point `#ifndef` would know that its been defined before so we dont run the next statement and skip this entire thing.
- at the end:
  - `#endif`: tells where the body ends. usually add a comment after that to tell human readers which if statement is being terminated
![](HeaderFileGuard.png)

\
Makefiles are composed of a sequence of rules. Each rule has a:
- target: the file to be constructed
- recipe: command, or list of commands to create the target
  - if dependencies/prereqs are present, the recipes are executed if one or more of the dependencies are newer than the targt.
  - if no dependencies, the actions are only executed if the target doesn't exist.

What they look like:
```makefile
target: dependencies/prereqs...
  recipe # the white space before this is a `TAB` character and not spaces
```
Examples:
```makefile
compare_sorts.o: compare_sorts.c sorts.h
  gcc -c compare_sorts.c -o compare_sorts.o

sorts.o: sorts.c sorts.h
  gcc -c sorts.c -o sorts.h

compare_sorts: compare_sorts.o sorts.o
  gcc compare_sorts.o sorts.o -o compare_sorts

# can use the new following rule to replace all source files to object files
%.o: %.c sorts.h
  gcc -c $< -o $@

.PHONY: clean
clean:
  rm compare_sorts *.o
```
- `compare_sorts` depends on `compare_sorts.c` and `sorts.c`, and if either is updated, then the second line is run to rebuild compare_sorts
- `make` command without any CLI arguments will evaluate js the first rule (`compare_sort.o` in this example). But with CLI arguments (such as `make compare_sorts`), it will also look for all the dependencies for that rule, and if the `makefile` has recipes for this rules, then it run those commands as well.
- `make` makes these checks by checking the last udpated time for each of the relevant files. If we use `make` and the updated time for `compare_sorts.o` is after `compare_sorts.c` or `sorts.h`, then the recipe wont be run. but if the updated time was before that of the other two files, then the recipe will be run.
- in the wildcard one:
  - `%` means that each `.o` file being built depends on the `.c` file of the same name and `sorts.h`
  - `$<` means the first name in the list of dependencies
  - `$@` is a variabel containing the name of the target
  - rule basically checks all object fiels and builds them based on similarly named source files
- for the last one:
  - `.PHONY` means that `clean` isnt actually a file, and is just a legal target
- MakeFiles can also have variables
  ```makefile
  OBJFILES = compare_sorts.o sorts.o

  %.o: %.c sorts.h
    gcc -c $< -o $@

  compare_sorts: $(OBJFILES)
    gcc $(OBJFILES) -o compare_sorts

  .PHONY: clean
  clean:
    rm compare_sorts *.o
  ```
- parts of a make file:
  - rule: the entire attached thing is a rule
    ```make
    %.o: %.c sorts.h
      gcc -c $< -o $@
    ```
  - target: `%.o`
  - prereq/dependency: `%.c sorts.h`
  - recipe: `gcc -c $< -o $@`
  - variable: `OBJFILES = compare_sorts.o sorts.o` and used further down in the code with `$(OBJFILES)`

\
System call is a function that requests a service from the OS. Examples:
- `void exit(int status);` - request to the OS to terminate the program. Clears the data structures adn stored data (variables, function stacks)
- IO calls are also system calls (read and write on low level, and scanf and printf are high level ones using the read/write low level calls). `printf` isnt a system call, its a library fn
- When a system call occurs, the control is given to the OS.
![](SystemCalls.png)

# Week 7
C PreProcessor:
- to run the preprocessor, we use the command `cpp`
- preprocessor replaces ALL instances of a macro with its assigned value, even if in comments
  - lets say there is a macro `#define MY_INT (42)` and a line in the program `int x = MY_INT; // assigning the val of MY_INT`. the preprocessor will make that line look like `int x = (42); // assigning the val of (42)`. however, if the line were `int x = MY_INT; // assigning the val of "MY_INT"`, then after the preprocesor run, it would look like `int x = (42); // assigning the val of "MY_INT"`.
  - It also won't replace parts of macros. For example, `int x = MY_INT; // assigning the val of MY_INTs` will become `int x = (42); // assigning the val of MY_INTs`

\
Process Models:\
alongside the normal memory model stack, the OS keeps track of some additional states for a process.
- each process has a unique identifier, `pid`
- each process is assosciated with a data structure called a process/task control bock which stores teh current values of important registers, open file descriptors and other things that the OS manages. Among the registers stored:
  - SP, Stack Pointer: ids the top of the stack (points to the stack block in the mem model)
  - PC, Program Counter: ids the next instruction to be executed (points to teh code block in mem model. is above the globals block)

![](ProcessTypes.png)
- Running: processes that are actively being processed by the CPU
- Read: processes that will run as soon as a processor is available
- Blocked: processes that are waiting further instructions

\
We make new processes using the `fork` system call, bcz the OS needs to set up data structures such as the process control block.\
To duplicate a process, OS copies the original process's address space, its data and the process control block. the newly created process is running the same code, has the same values for all vars in mem, and has the same val for PC and SP. Nealry identical, but hv diff PIDs and diff return vals for fork.\
The OG process is called the parent, and the new process is called the child. child has the same PC as the parent, so it starts exectuing just after fork. the value of `fork` in teh child process is 0, while in the parent process its the value of the child's PID. if fork fails, then the return value of fork is -1. Also, we don't know wether the child will be run first or the parent. It is different across runs. After forking, parent and child become 2 diff processes and hv diff memories foir example, so if the val of a var in child changes, those changes will not be reflected in the mem of the parent.

`getpid()` gets the current process's pid and `getppid()` gets the current process' parent's pid.\
![](ProcessRelationships.png)
Over here we can see that child processes have output even after the shell command `>`. This is bcz the shell command is js another process for the OS to handle and it ight have scheduled that proceess to run before finishing the run of other processes. We can get the shell back by just pressing `Enter` on teh keyboard after all the output is printed and voila, the sell would be back to running normally.

`wait` system call makes the parent process wait until all the child processes have been executed. We know a child process has terminated via the `stat_loc` argument
![](ProcessRelationshipWithWait.png)
Various bits in teh status argument are broken up and used for diff purposes:
- lowest 8 bits: tells wether it terminated normally or due to a signal such as `Ctrl+C`. THe lower 8 bits also tell which signal.
- exit val is in the next 8 bits

`stat_loc` has many macros for us to use:
- `WIFEXITED(status)` to check if it terminated normally
  - if yes, then we use `WEXIT(status)` to get the exit value of the process
- `WIFSIGNALED(status)` to check if it terminated due to a signal
  if yes, then we use `WTERMSIG(status)` to find out the number of the signal that cause the termination
- can use `abort()` to forcefully close a process.

With `wait`, a process can only wait for its current children.

What if the child terminates before parent calls `wait`? Then the process gets a state `Z` and becomes defunct. It becomes a 'zombie.' This is bcz the child process is done, but the OS needs to keep the exit info of the process in case the parent calls `wait`. So the OS cant delete the process control block of the terminated process. Zombie process is dead, but still hanging around in case the parent needs its termination status. The `init` process runs `wait` in a loop which collects the termination data of any process it has adopted. When the data is collected, the zombie disappears.\
What if the parent terminates before the child process? the child process is an 'orphan.' Who is the parent of an orphan process? When this happens (that is when orphans happen), then the orphans get a `ppid` of 1, the `init` process.

The `exec` family of fucntions are used to terminate a program and start a new one.\
When a process passes `execl`, the control is given to the OS. Over here the PC points to the line with the `execl` command, and SP points to the top of the stack. After `execl`, the new program is loaded on the code section of the memory stack and PC points to the first line of the program and SP points to the top of the stack. The lines after `execl` in the original program are never run. But, the new program thats loaded has the same PID as the one that called `execl`.

# Week 8
File descriptor `3` indicates an open file/communication channel. `stdin` has desc 0, `stdout` has 1 and `stderr` has 2.

Pipes are used to send data between related processes. Described by an array of two file descriptors: one for reading data from the pipe, and one for writing data to the pipe.\
When w run `pipe(fd)` system call, OS makes pipe data structure and open 2 file descriptors on the pipe. These descriptors are stored in `fd`. 0th element is used for reading and 1th element for writing to the pipe.\
`fork` makes a copy of all open file descriptors, so child gets all the open file descriptors. Afterthe fork call, the same pipe can read from and write to both the parent and the child. ![](Pipe.png) Pipers are unidirectional. This means that process will write to the pipe, while the other will read from the pipe. The one writing to the pipe can __never__ read from it. After deciding the communication direction, we MUST close the other file descriptors. If parent is writing to the file, then we close `f[0]` (the reading descriptor).![](PipeProgramEx.png)
We close the write file descriptor for the pipe `fd[1]` bcz when all the write file descriptors on th pipe are closed, a read on the pipe will return 0, indicating that there is no more data to read from the pipe. The child processes uses this to determine when the parent has finished writing.\
After a process is exited, all its open file descriptors are closed and the memory is cleared/freed.

![](ConcurrencyAndPipes.png)
1. if producer is adding data to the queue faster then the consumer is using it
2. consumer is using the data faster than the producer is producing it

This matters to us bcz the pipe is a queue data structure. The process writing to the pipe is the producer and the one reading from it is the consumer. OS makes sure that only one process is using the pipe at a time, so case 3 gets eliminated. If the consumer tried reading from an emtpy pipe, it will get blocked. If producer giving in data too fast, then the OS will cause a write to the pipe to block until there is space to write.

`dup2` is a system call that makes a copy of an open file descriptor. We can use it to reset the `stdout` file descriptor so that write to `stdout` go to our output file.
![](FDTable.png)
File descriptor is really an index into a table. Each process has its own `fd` table, which is stored in the PCB. And each `fd` table contains pointer to data structures that contian information about open files.\
After a `fork`, the child copies the file descriptor table from its parent. File objects aer shared by the parent and the child.\
We redirect using the command `dup2(filefd, fileno(stdout));`. Its in our best interests to close file descriptors we arent using.
![](Redirect.png)
$[\times]$ dup2 copies the file descriptor table from a parent process into a child process.\
$[\checkmark]$ dup2 is used when you want to reset standard input for a process to read from a file.\
$[\checkmark]$ dup2 takes two indices in the file descriptor table and resets one to refer to the same file object as the other.\
$[\times]$ dup2 is usually called in a process before you open any files.

Watch pipes video 5 bcz it has an example.\
It is important to close all file descriptors for writing on a pipe except the one that we plan to use because the read end of the pipe won't know when all the data has been sent until all write descriptors are closed.

# Week 9