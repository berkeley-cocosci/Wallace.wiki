#### Shared properties

All classes inherit a few shared properties from a classed called SharedMixin, which can be see in models.py. These properties are:

+ *id* - a unique number of every entry in each table. 1, 2, 3 and so on...
+ *creation_time* - the time at which the object was created.
+ *property1* - a generic column that can be used to store experiment specific details in String form.
+ *property2*, *3*, *4* and *5* - same as above.
+ *failed* - boolean indicating whether the object has failed which prompts Wallace to ignore it unless specified otherwise. Objects are usually failed to indicate something has gone wrong.
+ *time_of_death* - the time at which failing occurred.

### Participant

The Participant object corresponds to a real world participant. In most cases each person who takes part will have a corresponding entry in the Participant table. Participants can be associated with Nodes and Questions.

Columns in the Participant table in addition to those inherited from SharedMixin are:

+ *type* - a String giving the name of the class. Defaults to "participant". This allows experiments to subclass Participant.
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