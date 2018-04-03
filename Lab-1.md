## Background

When keyboards and monitors were first used in the early days of computers, all interaction with the computer was done by typing in characters and reading text displayed on the screen.  There were no mice and no graphics other than characters were displayed in the screen.  You can still interact with computers in this way; it is done using a program called a console or a terminal window.  It turns out that this old style interface is very useful and frequently used to this day by programmers and system administrators.  This is especially true for Linux systems, which are the predominate operating system for distributed computing resources on the Internet.  For this reason, in this course we will learn how to use the command line interface.

## Notes

* [Lecture Notes: Computer science](https://protovision.github.io/cse201_spring2018/notes/compsoft.html)
* [[Introduction]]
* [[Command Line]]
* [[Vi]]
* [[Screen]]
* [[Variables]]
* [[Input/Output]]

## Preparation (10 points)

You will do your assignments using a [Cloud9](https://c9.io/) workspace.  Your instructor will use your email to send you an invitation to join the _csusb_ team on Cloud9.  The email will have the word _support_ in the subject line.  When you receive this email, follow the link to create a free [Cloud9](http://c9.io/) account. Then do the following.

* Create a new workspace outside of the _csusb_ team with these options:
   * Select the team to "Don't set a team for this workspace."
   * Workspace name: cse201 (other name is OK)
   * Template: Blank
   * Access: Private
* Open the new workspace you created.
* Click _Share_ in the top right corner.
* Under the _Invite People_ box, invite csusbdt with _RW_ access.  Ask your TA for their Cloud 9 id and invite them.

## Learn the Command Line Interface (20 points)

For this assignment, you should complete the interactive [Codecademy command line tutorial](https://www.codecademy.com/en/courses/learn-the-command-line). You will need to create a free account with Codecademy for this purpose.  The tutorial covers topics that will not appear on quizzes or exams; see the description above and the list of example quiz questions to understand what type of problems you are expected to solve from memory in this course.

__command completion__

One helpful feature of the terminal window is called _command completion_. If you press tab in the command line, the system will try to complete what you are typing by looking for a matching filename.

__command history__

Another helpful feature is called _command history_. This feature allows you to access a record of commands that you previously entered. Use the up and down arrow keys to scroll through the command history. Press enter at any previously entered command to run it again.

### Experience Working with C++ (10 points)

This section explains how to write, compile and run a simple C++ console program in your remote Cloud9 workspace. The program is called a _hello program_ because when it runs, it prints _hello_.

Create a file named _hello.cpp_ in your Cloud9 workspace and fill it with the following contents.

~~~
#include <iostream>

using namespace std;

int main(int argc, char * args[]) {
    cout << "hello\n";
    return 0;
}
~~~

From a Cloud9 terminal window, run the following command to compile _hello.cpp_.

~~~
c++ hello.cpp
~~~

The above command generates an executable file named _a.out_. To run this file, issue the following from the command line.

~~~
./a.out
~~~

__problem:__

Modify the source code in _hello.cpp_ so that it displays a greeting to you, such as _Hello, David_.

Test that your changes produce an executable file that runs as expected.


