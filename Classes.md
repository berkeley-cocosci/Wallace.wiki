The classes involved in a Wallace experiment are: [Network](https://github.com/suchow/Wallace/wiki/Classes#network), [Node](https://github.com/suchow/Wallace/wiki/Classes#node), [Vector](https://github.com/suchow/Wallace/wiki/Classes#vector), [Info](https://github.com/suchow/Wallace/wiki/Classes#info), [Transmission](https://github.com/suchow/Wallace/wiki/Classes#transmission), [Transformation](https://github.com/suchow/Wallace/wiki/Classes#transformation), [Participant](https://github.com/suchow/Wallace/wiki/Classes#participant) and [Question](https://github.com/suchow/Wallace/wiki/Classes#question). The code for all these classes can be seen in models.py. All of the classes have a corresponding table in the database, with each instance stored as a row in the relevant table. Accordingly, each class is defined, in part, by the columns that constitute the table it is stored in. In addition, the classes have relationships to other objects and a number of functions.

The classes have relationships to each other as shown in the diagram below (be careful about which way the arrows point). A Node is a point in a Network that might be associated with a Participant. A Vector is a directional connection between two Nodes. An Info is a piece of information created by a Node. A Transmission is an instance of an Info being sent along a Vector. A Transformation is a relationship between two Infos. A Question is a piece of information created by a Participant.

![](https://github.com/suchow/Wallace/blob/master/wiki/images/class%20chart.jpg)

### Network

The Network object can be imagined as a set of other objects with some functions that perform operations over those objects. The objects that Networks have direct access to are all the Nodes in the network, the Vectors between those Nodes, Infos created by those Nodes, Transmissions sent along the Vectors by those Nodes and Transformations of those Infos. Participants and Questions do not exist within Networks. An experiment may involve multiple Networks, Transmissions can only occur within networks, not between them.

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
+ *role* - a String identifying the purpose of the Network. Any value can be used, but by default Wallace treats Networks with a role of "practice" differently.

#### Relationships

+ *all_nodes* - all the Nodes in the network. 
+ *all_vectors* - all the Vectors in the network.
+ *all_infos* - all the Infos in the network.
+ *networks_transmissions* - all the Transmissions in the network.
+ *networks_transformations* - all the Transformations in the network.

#### Functions

network.**\_\_repr\_\_**()   
Return a simple string representation of the network.

network**.\_\_json\_\_**()   
Return a json object with all the attributes of the network.

network**.calculate_full**()   
Update attribute network.full to reflect current network size.

network**.fail**()   
Set network.failed to True and network.time_of_death to now. Instruct all not-failed nodes in the network to fail.

network**.infos**([*type, failed*])   
Return a list of infos in the network (i.e., infos made by nodes in the network). If specified, *type* filters by class. By default failed infos are excluded, to include only failed infos use *failed=True*, for all infos use *failed="all"*.

network**.latest_transmission_recipient**()   
Return the node that most recently received a transmission.

network**.nodes**([*type, failed, participant_id*])   
Return a list of nodes in the network. If specified, *type* filters by class and *participant_id* filters by the nodes' associated participants. By default failed nodes are excluded, to include only failed nodes use *failed=True*, for all nodes use *failed="all"*.

network**.print_verbose**()   
Print a verbose description of the network.

network**.size**([*type, failed*])   
Return the number of nodes in the network. If specified, *type* filters by class. By default failed nodes are excluded, to include only failed nodes use *failed=True*, for all nodes use *failed="all"*.

network**.transformations**([*type, failed*])   
Return a list of transformations in the network (i.e., transformations by nodes in the network). If specified, *type* filters by class. By default failed transformations are excluded, to include only failed transformations use *failed=True*, for all transformations use *failed="all"*.

network**.transmissions**([*status, failed*])   
Return a list of transmissions in the network. *status* can be "pending" or "received" (default is "all"). By default failed transmissions are excluded, to include only failed transmissions use *failed=True*, for all transmissions use *failed="all"*.

network**.vectors**([*failed*])   
Return a list of vectors in the network. By default failed vectors are excluded, to include only failed vectors use *failed=True*, for all vectors use *failed="all"*.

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
+ *all_outgoing_vectors* - all the vectors going out from this Node.
+ *all_incoming_vectors* - all the vectors coming in to this Node.
+ *all_infos* - all Infos created by this Node.
+ *all_outgoing_transmissions* - all Transmissions sent from this Node.
+ *all_incoming_transmissions* - all Transmissions sent to this Node.
+ *transformations_here* - all transformations that took place at this Node.

### Vector

A vector is a directional link between two nodes. Nodes connected by a vector can send Transmissions to each other, but because Vectors have a direction, two Vectors are needed for bi-directional Transmissions.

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
+ *all_transmissions* - all Transmissions sent along the Vector.

### Info

An Info is a piece of information created by a Node. It can be sent along Vectors as part of a Transmission.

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
+ *all_transmissions* - all Transmissions of this Info.
+ *transformation_applied_to* - all Transformations of which this info is the info_in
+ *transformation_whence* - all Transformations of which this info is the info_out

### Transmission

A transmission represents an instance of an Info being sent along a Vector. Transmissions are not necessarily received when they are sent (like an email) and must also be received by the Node they are sent to.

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

A Transformation is a relationship between two Infos. It is similar to how a Vector indicates a relationship between two Nodes, but whereas a Vector allows Nodes to Transmit to each other, Transformations don't allow Infos to do anything new. Instead they are a form of book-keeping allowing you to keep track of relationships between various Infos.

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

#### Relationships

+ *all_questions* - all the questions associated with this participant.
+ *all_nodes* - all the Nodes associated with this participant.

#### Methods

participant**.\_\_json\_\_**()   
Return a json object with all the attributes of the participant.

participant**.fail**()   
Set participant.failed to True and participant.time_of_death to now. Instruct all not-failed nodes associated with the participant to fail.

participant.**infos**([*type*, *failed*])   
Return a list of infos produced by nodes associated with the participant. If specified, *type* filters by class. By default, failed infos are excluded, to include only failed nodes use *failed=True*, for all nodes use *failed="all"*. Note that failed filters the infos, not the nodes - infos from all nodes (whether failed or not) can be returned.

participant.**nodes**([*type*, *failed*])   
Return a list of nodes associated with the participant. If specified, *type* filters by class. By default failed nodes are excluded, to include only failed nodes use *failed=True*, for all nodes use *failed="all"*.

participant.**questions**([*type*])   
Return a list of questions associated with the participant. If specified, *type* filters by class.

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

#### Methods

question**.fail**()   
Set question.failed to True and question.time_of_death to now.

***

***
