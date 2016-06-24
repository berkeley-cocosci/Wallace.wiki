The classes involved in a Wallace experiment are: Experiment, Network, Node, Vector, Info, Transmission, Transformation, Participant and Question. The Experiment class describes how the other classes are used to successfully run an experiment. All the other classes have a corresponding table in the database, with each instance stored as a row in the relevant table. Accordingly, each class is defined, in part, by the columns that constitute the table it is stored in. In addition, the classes have a number of functions.

The classes have relationships to each other as shown in the diagram below. A Network is a collection of Nodes and Vectors. A Node is a point in a Network. A Vector is a directional connection between two Nodes. An Info is a piece of information created by a Node. A Transmission is an instance of an Info being sent along a Vector. A Transformation is a relationship between two Infos. A Participant is an object corresponding to a real-world participant. A Question is a piece of information created by a Participant.

![](https://github.com/suchow/Wallace/blob/master/wiki/images/class%20chart.png)
Note that the arrow from Participant to Node is grey because this is a non-mandatory relationship.

### Network

The Network object a set of Nodes and Vectors. An experiment may involve multiple Networks, but communication is not possible between them.

#### Columns

+ *id* - a unique number for every entry. 1, 2, 3 and so on...
+ *creation_time* - the time at which the Network was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the Network has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.
+ *type* - a String giving the name of the class. Defaults to "network". This allows subclassing.
+ *max_size* - the maximum number of Nodes the Network can contain.
+ *full* - a boolean indicating whether the network has reached its max_size.
+ *role* - a String identifying the purpose of the Network. By defaults to "experiment", Wallace treats Networks with a role of "practice" differently. Custom values can be used. 

### Node

Each Node represents a single point in a single network. A Node must be within a Network and may also be associated with a Participant.

#### Columns

+ *id* - a unique number for every entry. 1, 2, 3 and so on...
+ *creation_time* - the time at which the Node was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the Node has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.
+ *type* - a String giving the name of the class. Defaults to "node". This allows subclassing.
+ *network_id* - the id of the network the node is in.
+ *participant_id* - the id of the participant the node is associated with.

#### Relationships

+ *network* - the network the node is in.
+ *participant* - the participant the node is associated with.

### Vector

A vector is a directional link between two nodes. Nodes connected by a vector can transmit infos to each other, but because Vectors have a direction, two vectors are needed for bi-directional transmissions.

#### Columns

+ *id* - a unique number for every entry. 1, 2, 3 and so on...
+ *creation_time* - the time at which the Vector was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the Vector has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.
+ *type* - a String giving the name of the class. Defaults to "vector". This allows subclassing.
+ *origin_id* - the id of the Node at which the vector originates.
+ *destination_id* - the id of the Node at which the vector terminates.
+ *network_id* - the id of the network the vector is in.

#### Relationships

+ *origin* - the Node at which the vector originates.
+ *destination* - the Node at which the vector terminates.
+ *network* - the network the vector is in.

### Info

An Info is a piece of information created by a Node. It can be sent along vectors.

#### Columns

+ *id* - a unique number for every entry. 1, 2, 3 and so on...
+ *creation_time* - the time at which the Info was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the Info has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.
+ *type* - a String giving the name of the class. Defaults to "info". This allows subclassing.
+ *origin_id* - the id of the Node that created the info.
+ *network_id* - the id of the network the info is in.
+ *contents* - the contents of the info. Must be stored as a String.

#### Relationships

+ *origin* - the Node that created the info.
+ *network* - the network the info is in.

### Transmission

A transmission represents an instance of an info being sent along a vector. Transmissions are not necessarily received when they are sent (like an email).

#### Columns 

+ *id* - a unique number for every entry. 1, 2, 3 and so on...
+ *creation_time* - the time at which the Transmission was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the Transmission has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.
+ *type* - a String giving the name of the class. Defaults to "transmission". This allows subclassing.
+ *origin_id* - the id of the Node that sent the transmission.
+ *destination_id* - the id of the Node that the transmission was sent to.
+ *vector_id* - the id of the vector the info was sent along.
+ *network_id* - the id of the network the transmission is in.
+ *info_id* - the id of the info that was transmitted.
+ *receive_time* - the time at which the transmission was received.
+ *status* - the status of the transmission, can be:
    + *pending* - transmission has been sent, but not received.
    + *received* - transmissions has been sent and received.

#### Relationships

+ *origin* - the Node that sent the transmission.
+ *destination* - the Node that the transmission was sent to.
+ *vector* - the vector the info was sent along.
+ *network* - the network the transmission is in.
+ *info* - the info that was transmitted.

### Transformation

A Transformation is a relationship between two infos. It is similar to how a Vector indicates a relationship between two Nodes, but whereas a Vector allows Nodes to Transmit to each other, Transformations don't allow Infos to do anything new. Instead they are a form of book-keeping allowing you to keep track of relationships between various Infos.

#### Columns

+ *id* - a unique number for every entry. 1, 2, 3 and so on...
+ *creation_time* - the time at which the Transformation was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the Transformation has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.
+ *type* - a String giving the name of the class. Defaults to "transformation". This allows subclassing.
+ *node_id* - the id of the Node that did the transformation.
+ *network_id* - the id of the network the transmission is in.
+ *info_in_id* - the id of the info that was transformed.
+ *info_out_id* - the id of the info produced by the transformation.

#### Relationships

+ *node* - the Node that did the transformation.
+ *network* - the network the transmission is in.
+ *info_in* - the info that was transformed.
+ *info_out* - the info produced by the transformation.

### Participant

The Participant object corresponds to a real world participant. Each person who takes part will have a corresponding entry in the Participant table. Participants can be associated with Nodes and Questions.

#### Columns

+ *id* - a unique number for every entry. 1, 2, 3 and so on...
+ *creation_time* - the time at which the Participant was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the Participant has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.
+ *type* - a String giving the name of the class. Defaults to "participant". This allows subclassing.
+ *worker_id* - A String, the worker id of the participant.
+ *assignment_id* - A String, the assignment id of the participant.
+ *unique_id* - A String, a concatenation of the worker_id and assignment_id, used by psiTurk.
+ *hit_id* - A String, the id of the hit the participant is working on.
+ *mode* - A String, the mode in which Wallace is running: live, sandbox or debug.
+ *end_time* - The time at which the participant finished.
+ *base_pay* - The amount the participant was paid for finishing the experiment.
+ *bonus* - the amount the participant was paid as a bonus.
+ *status* - String representing the current status of the participant, can be:
    + *working* - participant is working
    + *submitted* - participant has submitted their work
    + *approved* - their work has been approved and they have been paid
    + *rejected* - their work has been rejected
    + *returned* - they returned the hit before finishing
    + *abandoned* - they ran out of time
    + *did_not_attend* - the participant finished, but failed the attention check
    + *bad_data* - the participant finished, but their data was malformed
    + *missing notification* - this indicates that Wallace has inferred that an MTurk notification corresponding to this participant failed to arrive. This is an uncommon, but potentially serious issue.

### Question

A Question is a way to store information associated with a Participant as opposed to a Node (Infos are made by Nodes, not Participants). Questions are generally useful for storing responses debriefing questions etc.

#### Columns

+ *id* - a unique number for every entry. 1, 2, 3 and so on...
+ *creation_time* - the time at which the Question was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the Question has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.
+ *type* - a String giving the name of the class. Defaults to "question". This allows subclassing.
+ *question_id* - a number. E.g., each participant might complete three questions numbered 1, 2, and 3.
+ *question* - the text of the question.
+ *response* - the participant's response. Stored as a string.

#### Relationships

+ *participant* - the participant who answered the question.

### Methods common to all Nodes

#### kill()
Sets the status of the Node to dead. This may be used to distinguish Nodes that have completed all actions they will ever do from those that are ongoing.

#### fail()
Sets the status of the Node to failed. This is used to indicate that the Node has done something wrong and needs to be removed from the Network. For example, if a participant gives nonsense responses to a trial you can fail() that Node. Wallace will automatically find replacements for failed nodes.

#### get_incoming_vectors(status="alive")
Returns a list of all the Vectors starting at the Node. By default only alive Vectors are returned, you can alternatively request "all" or "dead" Vectors.

#### get_outgoing_vectors(status="alive")
Returns a list of all the Vectors arriving at the Node. By default only alive Vectors are returned, you can alternatively request "all" or "dead" Vectors.

#### get_upstream_nodes()
FIX!

#### get_downstream_nodes()
Fix!

#### get_infos()
FIX!

#### connect_to(other_node)
Links the Node to the other_node by creating a new Vector between them. Can be passed either a single Node or a list of Nodes. If a Vector already exists from the Node to the other_node a warning is printed to the console but no Vector is created.

#### connect_from(other_node)
This is the reverse of connect_to().

#### transmit(what, to_whom)
Sends the Info(s) specified by what from this Node to the other node(s) specified by to_whom. The transmission of a particular Info to another Node creates a new Transmission. Nodes can only transmit Infos they are the origin of and can only transmit to other nodes that they are connected to. The argument what can be an Info, a list of Infos, a subclass of Info (in which case all Infos belonging to that subclass are transmitted), a list of subclasses of Info or a mixed list of Infos and subclasses of Info. If no value of what is specified the Nodes _what() method is called to generate a value.
Similarly, to_whom can be a Node, a list of Nodes, a subclass of Node, a list of subclasses of Node or a mixed list of Nodes and subclasses of Node. If no value of to_whom is specified the Nodes default _to_whom() method is called to generate a value.

#### _what()
Returns a value for the argument what in transmit() if none was specified by the user. By default this returns the class Info meaning that the Node will transmit all Infos it has created.

#### _to_whom()
Returns a value for the argument to_whom in transmit() if none was specified by the user. By default this returns the class Node meaning that the Node will transmit to all Nodes it is connected to.

#### observe()
This is a special way to interact with Environments (a subclass of Node). Observe calls the environment's get_observed() function. By default this transmits _what() to the observer. However, unlike transmit, it also returns the value of _what(), allowing you to do this: `some_info = node.observe(environment)`. This allows you to get the contents of the info(s) sent by the environment without having to do a query.

#### update(infos)
Provides default behavior in response to the receipt of Infos and is called by receive() and receive_all(). Needs to be overridden.

#### receive_all()
Looks up all pending transmissions, marks them all as received and then passes them as a list to update().

#### receive(thing)
This is the equivalent of receive_all() but for a single transmission. The argument thing specifies what is being received, which can either be a specific pending transmission or a specific Info that has been transmitted. The meaning of this is that you can receive a specific transmission now, whilst other transmissions remain pending. Note that Transmissions need to already have been sent using transmit() before they can be received.






