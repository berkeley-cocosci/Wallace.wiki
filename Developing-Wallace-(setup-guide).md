# Developing Wallace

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