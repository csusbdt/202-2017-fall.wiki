## Unix Screen Utility

__Installation__

Because I like to use the Unix screen utility when I work, I installed it with the following command.

    sudo apt-get install screen

If this doesn't work, you might need to update apt-get as follows and then try again.

    sudo apt-get update

Then I created _~/.screenrc_ with the following contents to skip screen's intro message.

    startup_message off

You can create _~/.screenrc_ with a text editor or you can create it with the following command.
Note the use of the redirection operator to channel the output of the echo command into a file.

    echo "startup_message off" > ~/.screenrc

__Common Commands__

Here are the screen commands I use:

command        | description
---------------|-------------
screen         | Type in _screen_ in the console to start a screen session.
exit           | Exit a screen instance.  When you exit all screen instances, the screen program exits and your screen session is over. You should always cleanly exit all your screen instances when you want to stop working unless you want to keep a session going to resume later.
CTR-A <br> C   | Create a screen instance.
CTR&#8209;A&nbsp;spacebar | Switch to next screen instance.
screen -d      | Detach a screen session.
screen -r      | Resume a detached screen session.
screen&nbsp;&#8209;dr    | Detach and resume a screen session. This is needed in case you didn't exit a screen session cleanly.
