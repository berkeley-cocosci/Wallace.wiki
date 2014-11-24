If you want to run experiments on Wallace, start at [Running Wallace](https://github.com/suchow/Wallace/wiki#running-wallace).   
If you would like to contribute to Wallace, start at [Developing Wallace](https://github.com/suchow/Wallace/wiki#developing-wallace).


# Running Wallace

1. You will need to have Python 2.7 installed. You can check what version of Python you have by running:

    ```
    python --version
    ```

    If you do not have Python 2.7 installed, you can install it from the [Python website] (https://www.python.org/downloads/).

2. Install Postgres from [postgresapp.com](http://postgresapp.com). This will require downloading a zip file, unzipping the file and installing the unzipped application. 

   You will then need to add Postgres to your PATH environmental variable. If you use the default location for installing applications on OSX (namely `/Applications`), you can adjust your path by running the following command:

    ```
    export PATH="/Applications/Postgres.app/Contents/Versions/9.3/bin:$PATH"
    ```
   NB: If you have installed a more recent version of Postgres(e.g., the [the upcoming version 9.4](https://github.com/PostgresApp/PostgresApp/releases/tag/9.4rc1)) you may need to alter that command slightly to accommodate the more recent version number. If you need to, or want to double check which version to include run `ls /Applications/Postgres.app/Contents/Versions/`. Whatever number that returns is the version number that you should place in the `export` command above. If it does not return a number, you have not installed Postgres correctly in you /Applications folder or something else is horribly wrong. :(

3. Install Wallace and its dependencies using pip (`pip install wallace`). Or, if you want to develop with Wallace, follow the instructions below (in the section [Developing Wallace](https://github.com/suchow/Wallace/wiki#developing-wallace)).

## Testing Wallace
1. Change directory to the `bartlett1932` demo.
    ```
    cd examples/bartlett1932
    ```

2. Run the demo.
    ```
    wallace debug
    ```

## Developing Wallace

These instructions replace `pip install wallace`, for people who wish to install a development version. If you have not completed Steps 1 and 2 in the instructions above, **make sure you do these steps before continuing**.

If you would like to develop Wallace, you will need to set up a virtual environment (you only need to run these commands once):

```
pip install virtualenv
pip install virtualenvwrapper
export WORKON_HOME=~/Envs
mkdir -p $WORKON_HOME
source $(which virtualenvwrapper.sh)
mkvirtualenv wallace
```

In the future, you can work on your virtual environment by running:

```
source $(which virtualenvwrapper.sh)
workon wallace
```

(To stop working on the virtual environment, just run `deactivate`).

Now, clone the git repository:

```
git clone https://github.com/suchow/Wallace
```

This will create a directory called `Wallace` in your current directory. Change into the directory and then run `setup.py`:

```
cd Wallace
python setup.py develop
```

Now we need to install dependencies. Install the python requirements by running the following command:

```
pip install -r requirements.txt
```

Now, return to the rest of the setup instructions (starting with Step 4 above).