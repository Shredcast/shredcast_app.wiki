# Dev Setup (OSX)
Follow this and you'll have our stack set up on your machine! Woohoo! Before you start, make sure you've cloned this repository to your local machine. Github has a bunch of guides on how to do that and I don't feel like re-typing them. If you have trouble, ask me (Max). Make a folder in your "projects" directory or wherever you keep your code projects) called shredcast, and clone the repository into there.

## Django and company
Before we install Django, we need to set up a nice little Python dev environment.  
Luckily, python3.4 comes bundled with pretty much all the goodies we need, right out of the box. Start with that.

1. Install Python 3.4.3 from here: https://www.python.org/downloads/

As mentioned, python3.4 comes with some awesome goodies, namely pip and pyvenv which are the bread and butter of our python environment. Pip is what we will use to install all our project's dependencies (like Django!). Most python developers have many python projects going on at once, and pip doesn't provide any support for keeping different versions of dependencies separate. Luckily, pyvenv does. Essentially, it allows us to isolate all our python package installations and only use them when we want to.

But first you need a database for Django to actually function as a backend and store data. We're gonna go with PostgreSQL since that's what all the smart people say to use. Go to the Postgres.app [site](http://postgresapp.com/) and follow their instructions -- get Postgres 9.4. Next, install [Postico](https://eggerapps.at/postico/), this will be our GUI for the database we use.

Now, in Terminal, run `export PATH=$PATH:/Applications/Postgres.app/Contents/Versions/9.4/bin`. Pip doesn't always play nice with Postgres-related dependencies, so we have to give it some help.

Back to Python fun now.

2. cd into your shredcast folder.
3. run `pyvenv-3.4 shred`. This created a pyvenv (which I think is short for "python virtual environment"; an environment that will contain our dependencies and allow us to only use them when we want to).
4. run `source/shred/bin/activate`. This turns on our pyvenv by running the activate command located deep in the new directory that `pyvenv-3.4 shred` created. Now we can start installing stuff without potentially interfering with whatever other python projects we have (or might have later on).
5. There should now be a (shred) preceding your Terminal lines. That means you're in your pyvenv (to get out of it, just run `deactivate`...but not now, we've got installations to do).
6. Now for the money shot. Run `pip install -r requirements/local.txt`.

The rest of the steps can be found [here](http://cookiecutter-django.readthedocs.org/en/latest/developing-locally.html) (I already told you to do the first one so I could explain requirements files).