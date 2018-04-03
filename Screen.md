## Unix Screen Utility

The Unix screen utility is a program that enables you create any number of instances of the command line interface that are accessed as a list of virtual screens.

Cloud9 lets the user install screen and other utilities (such as emacs, etc.).  You use the command `apt-get` to do this.
In Cloud 9, you need to tell apt-get to update its list of available packages (utility programs).

    sudo apt-get update

After doing this, you can have apt-get install screen.

    sudo apt-get install screen

After installing screen, I normally disable screen's intro message.
To do this, create file _~/.screenrc_ with the following contents.

    startup_message off

You can create this file with a text editor such as [[Vi]] or you can create it 
by redirecting the standard output stream of the echo command to
the file named `.screenrc` in the home directory.

    echo "startup_message off" > ~/.screenrc

Note that file names starting with a period are considered _hidden_ by programs
such as `ls`.

Here are the screen commands I use:

command        | description
---------------|-------------
screen         | Type in _screen_ in the console to start a screen session.
exit           | Exit a screen instance.  When you exit all screen instances, the screen program exits and your screen session is over. You should always cleanly exit all your screen instances when you want to stop working unless you want to keep a session going to resume later.
CTR-A <br> C   | Create a screen instance.
CTR-A spacebar | Switch to next screen instance.
screen -d      | Detach a screen session.
screen -r      | Resume a detached screen session.
screen -dr     | Detach and resume a screen session. This is needed in case you didn't exit a screen session cleanly.
