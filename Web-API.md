The Wallace server comes with a number of pre-existing routes by which the front-end can communicate with the back end. Many of these routes correspond to specific functions of Wallace's [classes](https://github.com/suchow/Wallace/wiki/Classes), particularly Node.

#### Miscellaneous routes

**/ad_address/\<mode>/\<hit_id>** [get]   
Used to get the address of the experiment on the psiTurk server and to return participants to MTurk upon completion of the experiment. This route is pinged automatically by the function `submit_assignment` in wallace.js.

**/\<directory>/\<page>** [get]   
Returns the html page with the name \<page> from the directory called \<directory>.

**/summary** [get]   
Returns a summary of the statuses of Participants.

**/\<page>** [get]   
Returns the html page with the name \<page>.

#### Experiment routes

**/experiment_property/\<property>** [get]   
Returns the value of the requested property as a json `<property>`.

**/launch** [post]   
Initializes the experiment and opens recruitment. This route is automatically pinged by Wallace.

**/network/\<network_id>** [get]   
Returns a json description of the requested network as `network`.

**/node/\<node_id>/neighbors** [get]   
Returns a list of json descriptions of the node's neighbors as `nodes`. Neighbors are identified by calling `node.neighbors()`. *node_type* and *connection* can be passed as data and will be forwarded as arguments. Requesting node and list of neighbors are also passed to experiment method `node_get_request(*node, nodes*)`.

**/node/\<node_id>/vectors** [get]   
Returns a list of json descriptions of vectors connected to the node as `vectors`. Vectors are identified by calling `node.vectors()`. *direction* and *failed* can be passed as data and will be forwarded as arguments. Requesting node and list of vectors are also passed to experiment method `vector_get_request(*node, vectors*)`. 

**/node/\<participant_id>** [post]   
Create a node for the specified participant. The route calls the following experiment methods: `get_network_for_participant(*participant*)`, `create_node(*network, participant*)`, `add_node_to_network(*node, network*)`, and `node_post_request(*participant, node*)`. Returns a json description of the created node as `node`.

**/participant/\<participant_id>** [get]   
Returns a json description of the requested participant as `response.participant`.

**/participant/\<worker_id>/\<hit_id>/\<assignment_id>/\<mode>** [post]   
Create a participant. Returns a json description of the participant as `response.participant`.

**/question/\<participant_id>** [post]   
Create a question. *question*, *response* and *question_id* should be passed as data. Does not return anything.
