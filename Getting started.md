# Running Wallace

1. You will need to have Python 2.7 installed. You can check what version of Python you have by running:

```
python --version
```

If you do not have Python 2.7 installed, you can install it from the [Python website](https://www.python.org/downloads/).

1. Install Wallace and its dependencies using pip (`pip install wallace`).
2. Install the [Heroku toolbelt](https://toolbelt.heroku.com/).
3. Sign up for accounts with the following services, which will make it possible for you to deploy Wallace experiments on the web: [psiTurk](https://psiturk.org/register), [Amazon Web Services](http://aws.amazon.com/), [Amazon Mechanical Turk](https://requester.mturk.com/) and [Heroku](https://www.heroku.com/).
4. Place your psiTurk and Amazon Web Services credentials in `~/.psiturkconfig`. 
5. Create a new Wallace experiment. Look through the existing experiments in the `/examples` folder, select one, and then create it, e.g. `wallace create --experiment bartlett1932`.
6. `cd` into the newly-created experiment directory.
7. Deploy your app for debugging `wallace debug`.

# Developing Wallace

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

Now we need to install dependencies. 

First, install Postgres from [postgresapp.com](http://postgresapp.com). You will need to adjust your path by running the following command:

```
export PATH="/Applications/Postgres.app/Contents/Versions/9.3/bin:$PATH"
```

Then, install the python requirements by running the following command:

```
pip install -r requirements.txt
```