# Getting Started: Developing Wallace

1. You will need to have Python 2.7 installed. You can check what version of Python you have by running:

    ```
    python --version
    ```

If you do not have Python 2.7 installed, you can install it from the [Python website] (https://www.python.org/downloads/). 

If you have Python 3.x installed and and symlinked to the command `python` and you don't want to overwrite this symlink because in your general environment `python3` proves to be more useful, we will have to take a different route. Click this link to see how. TODO: Link to solution of setting up a python2 virtualenv in a python3 environment. 

2. Install Postgres from [postgresapp.com](http://postgresapp.com). This will require downloading a zip file, unzipping the file and installing the unzipped application. 

   You will then need to add Postgres to your PATH environmental variable. If you use the default location for installing applications on OSX (namely `/Applications`), you can adjust your path by running the following command:

    ```
    export PATH="/Applications/Postgres.app/Contents/Versions/9.3/bin:$PATH"
    ```
   NB: If you have installed a more recent version of Postgres(e.g., the [the upcoming version 9.4](https://github.com/PostgresApp/PostgresApp/releases/tag/9.4rc1)) you may need to alter that command slightly to accommodate the more recent version number. If you need to, or want to double check which version to include run    
    `ls /Applications/Postgres.app/Contents/Versions/`    
    Whatever number that returns is the version number that you should place in the `export` command above. If it does not return a number, you have not installed Postgres correctly in you /Applications folder or something else is horribly wrong. :(

***

## Detailed installation for the environment in which to edit Wallace.

If you would like to develop Wallace, you will need to set up a virtual environment (you only need to run these commands once):

```
pip install virtualenv
pip install virtualenvwrapper
export WORKON_HOME=$HOME/.virtualenvs
mkdir -p $WORKON_HOME
source $(which virtualenvwrapper.sh)
mkvirtualenv wallace
```

These commands use `pip` the python package manager to install two packages `virtualenv` and `virtualenvwrapper`. They set up an environmental variable named `WORKON_HOME` with a string that gives a path to a subfolder of your home directory (`~`) called `Envs`, which the next command (`mkdir`) then makes according to the path described in `$WORKON_HOME` (recursively, due to the `-p` flag). That is where your environments will be stored. The `source` command will run the command that follows, which in this case locates the the `virtualenvwrapper.sh` shell script the contents of which are beyond the scope of this setup tutorial. If you want to know what it does a more in depth description can be found at [this page on `virtualenvwrapper.sh`](http://virtualenvwrapper.readthedocs.org/en/latest/install.html#python-interpreter-virtualenv-and-path). Finally the `mkvirtualenv` makes your first virtual environment which you've named `wallace`. 

In the future, you can work on your virtual environment by running:

```
source $(which virtualenvwrapper.sh)
workon wallace
```

NB: To stop working on the virtual environment, just run `deactivate`. If you ever need to see what environments you have (if you don't remember their names) use the command `workon` with no arguments

Now, navigate to the directory in which you want to house your development work on Wallace. Once you are there, clone the git repository using:

```
git clone https://github.com/suchow/Wallace
```

This will create a directory called `Wallace` in your current directory. Change into the directory and then run `setup.py` with the argument `develop`:

```
cd Wallace
python setup.py develop
```

Now we need to install dependencies. Note, that you should be in your virtual environment before doing this. If you want to extra sure, run the command `workon wallace`, which will ensure that you are in the right virtual environment.

Then, install the python requirements by running the following command:

```
pip install -r requirements.txt
```

Once that's finished, we need to input the credentials for 3rd party applications including Amazon Web Services (AWS), Amazon Mechanical Turk (AMT), PsiTurk & Heroku. [Instructions for this process as it applies to Wallace live at this page.](https://github.com/suchow/Wallace/wiki/Setting-up-AWS,-psiTurk,-MTurk,-and-Heroku)