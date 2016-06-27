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
+ known_classes - dictionary, the classes Wallace can make in response to front-end requests. Experiments can add new classes to this dictionary.

#### Functions

experiment**.\_\_init\_\_**(*session*)   
Create the experiment class. Sets the value of attributes, see above.

experiment**.add_node_to_network**(*node, network*)
Pass the *node* to *network.add_node()*.

experiment**.attention_check**(*participant*)   
Return a boolean value indicating whether the *participant*'s data is acceptable. This is mean to check the participant's data to determine that they paid attention. This check will run once the *participant* completes the experiment. By default performs no checks and returns True. See also experiment.data_check().

experiment**.bonus**(*participant*)   
Return the value of the bonus to be paid to *participant*. By default returns 0.

experiment**.bonus_reason**(*participant*)
Return a string that will be included in an email sent to the *participant* receiving a bonus. By default it is "Thank you for participant! Here is your bonus."

experiment**.data_check**(*participant*)   
Return a boolean value indicating whether the *participant*'s data is acceptable. This is meant to check for missing or invalid data. This check will be run once the *participant* completes the experiment. By default performs no checks and returns True. See also, experiment.attention_check().

experiment**.get_network_for_participant**(*participant*)   
Return a network that the *participant* can join. If not networks are available returns None. By default participants can participate only once in each network and participants first complete networks with role="practice" before doing all other networks in a random order.

experiment**.make_node_for_participant**(*participant, network*)
Return a new node associated with the *participant* and in *network*. The type of node is determined by experiment.node_type().

experiment**.networks**(*[role, full]*)   
Return a list of networks. Can filter by *role* (String) and *full* (Boolean), both default to "all".

experiment**.node_type**(*network*)   
Return the class of node to be created for the passed *network*.

experiment**.receive_transmissions**(*transmissions*)   
Mark all *transmissions* as received.

experiment**.setup**()   
Create networks if none are present.
