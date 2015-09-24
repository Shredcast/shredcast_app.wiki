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
7. Press the 'a' key to enter edit (Insert) mode, then add the following four lines:  
`export WORKON_HOME=$HOME/.virtualenvs`  
`export PROJECT_HOME=$HOME/Devel`  
`export VIRTUALENVWRAPPER_SCRIPT=/usr/local/bin/virtualenvwrapper.sh`  
`source /usr/local/bin/virtualenvwrapper_lazy.sh`
8. Press ESC to exit edit mode, and type :x followed by enter to save and quit.

Now that you've set up your .bash_profile, there's some more Terminal work to be done.

1. cd into your shredcast folder (where you cloned this repo)
2. Run: `mkvirtualenv shred`. Terminal should now show (shred) to the left of its usual path type stuff.

It's finally time to install Django and friends into our virtualenv. Essentially, after you run `workon [virtualenv name]`, everything you install via pip will only be present when you're "working on" the `shred` virtualenv. You can always tell by the (shred) to the left of your Terminal path. In case you were wondering, you can exit your virtualenv at any time by running `deactivate`.

On installing Django (copied from Two Scoops of Django 1.8, the Bible that divines our stack):  
> To summarize how this works: a requirements 􏰊le is like a grocery list of Python packages that you want  
> to install. It contains the name and desired version of each package. You use pip to install packages  
> from this list into your virtual environment.

Now for the moment of truth. Make sure that you're in your virtualenv (is there a (shred) all the way to the left of your Terminal path?) and inside the shredcast folder. Then run: `sudo pip install Django==1.8.4`. It's that easy (isn't pip rad?). In the future we'll have to make sure we're all on the same version as they come out semi-regularly. I ended up with 1.8.4, which is why I had you specify that in the command above.

Now you need a database for Django to actually function as a backend and store data. We're gonna go with PostgreSQL since that's what all the smart people say to use. Go to the Postgres.app [site](http://postgresapp.com/) and follow their instructions. Next, install [Postico](https://eggerapps.at/postico/), this will be our GUI for the database we use.

Time to make sure you've got everything else required by our codebase. Run `pip install -r requirements/local.txt`. This essentially tells pip to look in the file located at requirements/local.txt and install everything listed there. Requirements files are crucial to keeping multiple dev environments in sync as they not only include names of dependencies we need, but version numbers as well.

The rest of the steps can be found [here](http://cookiecutter-django.readthedocs.org/en/latest/developing-locally.html) (I already told you to do the first one so I could explain requirements files).