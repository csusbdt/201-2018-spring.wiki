## Background

When keyboards and monitors were first used in the early days of computers, all interaction with the computer was done by typing in characters and reading text displayed on the screen.  There were no mice and no graphics other than characters displayed on the screen.  You can still interact with computers in this way; it is done using a program referred to as a console or terminal window.  It turns out that this old style interface is very useful and frequently used to this day by programmers and system administrators.  This is especially true for Linux, which is the predominate operating system for hosting distributed computing resources on the Internet.  

The terminal window is a command line interpreter;
it reads commands that you type in, such as _echo_,
and executes a corresponding program.
The command _echo_ is a program that displays its runtime command line arguments.

To better grasp the material you read for this course,
it's important to verify your understanding by running experiments.
This is a good time to start building this habit.
At this point, I suggest that you open a terminal window and enter the following command.

~~~
echo hello
~~~

The above command will run a program that displays the word _hello_.
The following source code is a partial implementation of the echo command
written in the C++ language.

~~~
#include <iostream>

int main(int argc, char * argv[]) {
    std::cout << argv[1] << "\n";  // These are two output operations to the standard 
                                   // output stream, evaluated left to right.
                                   // By default, the standard output stream
                                   // is assigned to the console window at runtime.
    return 0;
}
~~~

> __Advanced Topic__
> 
> The first parameter _argc_ is the number of space delimited command line arguments.
> The second parameter _argv_ is a sequence of pointers to strings representing the command line arguments.
> This sequence is numbered starting from 0.  The string in position 0 is accessed as `argv[0]`.

__Instructions__

Create a text file in your home directory named _echo.cpp_
that contains the above source code. 
You'll need a text editor to do this.
The editor that I use is [[Vi]].
There are other built-in editors, such as _emacs_, _nano_ and _pico_.

Compile the program with the following command.

~~~
c++ echo.cpp -o myecho
~~~

This generates an executable named _myecho_ in your current directory.
Run this executable by entering its pathname in the file system as follows.

~~~
./myecho hello
~~~

Verify that the program echos the word hello and any other word you use.
Observe that myecho is only a partial implementation of the echo command
by entering more than one argument.

~~~
echo x x    # prints x x
myecho x x  # prints x
~~~

> __Future Advanced Exercise__
> 
> As an exercise in _for_ loops and arrays,
> write a program that fully implements the echo command.
> You will have the tools to do this after studying arrays and loops.
> If you don't know what these are now, then you should not attempt this problem at this time.

## File system

Computers store data in files.
There are 2 types of files: files that simply contain references to other files (called directories) and files that contain other types of data.
These files are managed by an operating system component called a file system, which organizes the files into a tree structure.
The root node of the file system tree is a directory referred to as the root directory or root folder.
(The words _directory_ and _folder_ are interchangeable.)

Files within the file system are identified using pathnames.
These pathnames resemble addresses in that they specify a path through a hierarchy of containers to get to some desired target.  For example, the City of San Bernardino is in San Bernardino County, which is in California, which is in the United States.  We could write this address as a pathname as follows.

~~~
/USA/California/San_Bernardino_County/San_Bernardino_City
~~~

File system pathnames are similar. For example, each user in a system has a home directory.
Under OS X, the home directory is under another directory named _Users_.
If your username were _fred_ and you had a file stored in your home directory named _main.cpp_,
then the pathname to this file would be as follows.

~~~
/Users/fred/main.cpp
~~~

> Under OS X, type `ls /Users` at the command line to see a list of home directories.
> Under a typical setup of Linux, type `ls /home` to see a list of home directories.

The above pathname follows the UNIX syntax used by OS X, Linux, iOS, Android, FreeBSD, Raspbian, etc.
A similar pathname under Window variants would look as follows.

~~~
C:\Users\fred\main.cpp
~~~

## Current directory

The command line interpreter supports the concept of a _current directory_ in the file system.
This current directory is used to resolve a relative pathname to an absolute pathname.
The following is an example of a relative pathname that is used in a command to list the contents
of a folder named _temp_ somewhere in the file system.

~~~
ls temp
~~~

The command line interpreter uses the current directory in order to determine the location of the
folder named _temp_.  For example, suppose that user fred is located in the home folder _/home/fred_.
Then from this location, the command `ls temp` would be equivalent to the following.

~~~
ls /home/fred/temp
~~~

__Challenge:__

Provide an example of an absolute path that does not start with a slash.
Answer given below*.

## Required commands

At a minimum, you should learn the following UNIX commands for this course.  Questions on these will appear on the exams.  There are many other important UNIX commands but questions on them will not appear in any exam in this course.

command |                  description                 |  example
--------|----------------------------------------------|---------------------------
pwd     | print working directory                      | pwd
ls      | list files and directories                   | ls temp
ls -l   | produce long list with more details          | ls -l temp
ls -a   | list all, including hidden files             | ls -a temp
cd      | change directory                             | cd ../basics
cp      | copy file or directory                       | cp ex2.cpp ../a3/ex3.cpp
cp -r   | copy recursively                             | cp -r lab1 lab2
mv      | move file or directory (also used to rename) | mv hello.cpp bye.cpp
rm      | remove file or directory                     | rm a.out
mkdir   | make directory                               | mkdir basics
rmdir   | remove directory                             | rmdir basics
echo    | display something                            | echo $PATH
tree    | display a tree view of a folder              | tree .
cat     | display the contents of a file               | cat ~/.bash_profile
which   | display the pathname to a command            | which ls
touch   | change access info                           | touch hello.txt

You also need to know how to use the following special symbols:

 symbol  |                    meaning                       |   example
---------|--------------------------------------------------|---------------
   .     | current directory                                | ./a.out
  ..     | parent directory                                 | cd ..
   ~     | home directory                                   | rm ~/a.out
   $     | dereference symbol                               | $PATH
&lt;     | redirect std input to read from file             | ./a.out &lt; infile.txt
&gt;     | redirect std output to file (replace contents)   | ls &gt; outfile.txt
&gt;&gt; | redirect std output to file (append to contents) | ls &gt;&gt; outfile.txt
&#42;    | wildcard (matches zero or more characters)       | rm *.obj

__command completion__

One helpful feature of the terminal window is called _command completion_. If you press tab in the command line, the system will try to complete what you are typing by looking for a matching filename.

__command history__

Another helpful feature is called _command history_. This feature allows you to access a record of commands that you previously entered. Use the up and down arrow keys to scroll through the command history. Press enter at any previously entered command to run it again.

__absolute pathnames__

\* The pathname appearing in the command `ls ~` is absolute because it does not need to know the current directory to display the location of the named object, which is the user's home directory in this case.

__subcommands__

Use back ticks to execute subcommands.
The following _cat_ command contains a subcommand to display the pathname to an executable named _kronos_.

~~~
cat `which kronos`
~~~

On my system, the above command displays the following,
which is a script to open a wave file named _kronos.wav_.

~~~
open /Users/turner/ambient-music/fourth/kronos.wav
~~~

__Return Values__

A program returns an integer on termination.
Returning zero indicates success.
Returning nonzero indicates failure.
Normally, programs return nonzero integer values corresponding to specific error states or line of code.

The following program always succeeds.

~~~
int main(int argc, char * argv[]) {
        return 0;  // returning zero signals successful execution
}
~~~

You can use the return value of programs to build scripts useful to system administration tasks.
Assuming the code given above is stored in _success.cpp_,
the following commands display _success_.

~~~
c++ success.cpp -o success
./success || echo success
~~~

The character sequence `||` is interpreted as a _logical or_ operation
subject to short circuiting.
This means the command `A || B` results in one of the following three possibilities:

1. program A runs and fails and program B runs and succeeds, 
1. program A runs and fails and program B runs and fails,
1. program A runs and succeeds and program B does not run.

It will never be the case that program A runs and succeeds and program B runs.
This behavior is referred to as _short circuiting_.

In addition to short circuiting with _logical or_
it is also possible to short circuit with _logical and_,
which the following narrative goes into.

The following program always fails.

~~~
int main(int argc, char * argv[]) {
        return 1; // returning nonzero signals failed execution
}
~~~

Assuming the code given above is stored in _fail.cpp_,
the following commands do not display _This sentence is not echoed_.

~~~
c++ fail.cpp -o fail 
./fail && echo This sentence is not echoed.
~~~

The character sequence `&&` is interpreted as a _logical and_ operation
subject to short circuiting.
This means the command `A && B` results in one of the following three possibilities:

1. program A runs and succeeds and program B runs and succeeds, 
1. program A runs and succeeds and program B fails,
1. program A runs and fails and program B does not run.

It will never be the case that program A runs and fails and program B runs.
