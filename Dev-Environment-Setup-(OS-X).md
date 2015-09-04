# Dev Setup (OSX)
Follow this and you'll have our stack set up on your machine! Woohoo! Before you start, make sure you've cloned this repository to your local machine. Github has a bunch of guides on how to do that and I don't feel like re-typing them. If you have trouble, ask me (Max).

## Django and company
Before we install Django, we need to set up a nice little Python dev environment.  
This will include: pip (manager for Python packages/libraries, etc., this is what we'll use to install Django and it's dependencies) and virtualenv (with virtualenvwrapper) which helps isolate Django and its dependencies (i.e. allowing you to run multiple versions of Django if need be).

1. Install Python 3.4.3 from here: https://www.python.org/downloads/  
2. Install pip: open Terminal and run `sudo easy_install pip`
3. In Terminal, cd into your projects folder (where you have Shredcast cloned).
4. Install virtualenv from your projects folder: `pip install virtualenv`
5. Install virtualenvwrapper from your projects folder: `pip install virtualenvwrapper`

Now you need to make some changes to your .bash_profile so Terminal plays nice with virtualenvwrapper:

6. In Terminal, run: `vim ~/.bash_profile`. You're now using text editor VIM to edit a file which sets some stuff up for your Terminal when it opens.
7. Press the 'a' key to enter edit (Insert) mode, then add the following three lines:

    export WORKON_HOME=$HOME/.virtualenvs
    export PROJECT_HOME=$HOME/Devel
    source /usr/local/bin/virtualenvwrapper.sh

Then press ESC to exit edit mode, and type :x to save and quit.