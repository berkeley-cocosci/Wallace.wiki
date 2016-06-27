*Please note, this page assumes you have read the page concerning the [other classes](https://github.com/suchow/Wallace/wiki/Classes).*

The Experiment class is the final key class required by Wallace. The code for the Experiment class is in experiments.py. Unlike the other classes Experiments are not stored as an entry in a corresponding table, rather they are a set of instructions that tells the server what to do with the database when the server receives requests from outside. In order to run an experiment you will create your own custom subclass of the base Experiment class. The following describes the attributes and functions of the Experiment class.

#### Attributes

+ verbose - Boolean, determines whether the experiment logs output when running. Default is True.
+ task - String, the name of the experiment. Default is "Experiment title".
+ session - session, the experiments connection to the database.
+ practice_repeats - int, the number of practice networks (see [Network.role](https://github.com/suchow/Wallace/wiki/Classes#columns)). Default is 0.
+ experiment_repeats - int, the number of non practice networks (see [Network.role](https://github.com/suchow/Wallace/wiki/Classes#columns)). Default is 0.
+ recruiter - Recruiter, the Wallace class that recruits participants. Default is PsiTurkRecruiter.
+ initial_recruitment_size - int, the number of participants requested when the experiment first starts. Default is 1.
