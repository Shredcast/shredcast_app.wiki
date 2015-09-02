# Dev Setup (OSX)
Follow this and you'll have our stack set up on your machine! Woohoo!

## Django and company
Install Python 3.4.3 from here: https://www.python.org/downloads/
Install pip (this is where we'll be getting dope shit like Django): open Terminal and run sudo easy_install pip

In Terminal, cd into your projects folder (where you have Shredcast).

Install virtualenv from your projects folder: pip install virtualenv  

Install virtualenvwrapper from your projects folder: pip install virtualenvwrapper

Now you need to make some changes to your .bash_profile so Terminal plays nice with virtualenvwrapper:

in Terminal, run: vim ~/.bash_profile. You're now using text editor VIM to edit a file which sets some stuff up for your Terminal when it opens.

Press the 'a' key to enter edit (Insert) mode, then add the following three lines:

export WORKON_HOME=$HOME/.virtualenvs

export PROJECT_HOME=$HOME/Devel

source /usr/local/bin/virtualenvwrapper.sh

Then press ESC to exit edit mode, and type :x to save and quit.