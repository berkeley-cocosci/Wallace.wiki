If you just want to run experiments on Wallace go to [Running Wallace](https://github.com/suchow/Wallace/wiki/Getting-started#running-wallace).   
If you would like to develop Wallace go to [Developing Wallace](https://github.com/suchow/Wallace/wiki/Getting-started#developing-wallace).


# Running Wallace

1. You will need to have Python 2.7 installed. You can check what version of Python you have by running:

    ```
    python --version
    ```

    If you do not have Python 2.7 installed, you can install it from the [Python website] (https://www.python.org/downloads/).

2. Install Postgres from [postgresapp.com](http://postgresapp.com). You will need to adjust your path by running the following command:

    ```
    export PATH="/Applications/Postgres.app/Contents/Versions/9.3/bin:$PATH"
    ```

3. Install Wallace and its dependencies using pip (`pip install wallace`). Or, if you want to develop with Wallace, follow the instructions below (in the section [Developing Wallace](https://github.com/suchow/Wallace/wiki/Getting-started#developing-wallace)).
5. Sign up for accounts with the following services, which will make it possible for you to deploy Wallace experiments on the web: [psiTurk](https://psiturk.org/register), [Amazon Web Services](http://aws.amazon.com/), and [Amazon Mechanical Turk](https://requester.mturk.com/).
6. Place your psiTurk and Amazon Web Services credentials in `~/.psiturkconfig` (you may need to create this file; it should live in your home directory). The file should look like this:

    ```
    $ cat ~/.psiturkconfig
    [AWS Access]
    aws_access_key_id = YOUR_AWS_ACCESS_KEY_ID
    aws_secret_access_key = YOUR_AWS_SECRET_ACCESS_KEY

    [psiTurk Access]
    psiturk_access_key_id = YOUR_PSITURK_ACCESS_KEY_ID
    psiturk_secret_access_id = YOUR_PSITURK_SECRET_ACCESS_ID
    ```

4. Sign up for [Heroku](https://www.heroku.com/), and install the [Heroku toolbelt](https://toolbelt.heroku.com/). Then log in from the command line:

    ```
    heroku login
    ```

    You won't need to interact with Heroku directly from here on out -- the Wallace command line tool handles all of that for you.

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