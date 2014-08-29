## Node

```python
>>> from wallace import db, models
>>> session = db.init_db(drop_all=True)
>>> node = models.Node()
>>> session.add(node)
>>> session.commit()
>>> node
Node-92792f-base
```

### Attributes

* `uuid` -- the unique identifier of the node, which is generated automatically on creation.
* `type` -- the type of the node, which allows for custom models to inherit from the `Node` class. By default, the value is `'base'`.
* `creation_time` -- the time the node was created. This is set automatically on creation.
* `memes` -- the memes that were created by this node.
* `outdegree` -- the outdegree of this node (how many outgoing edges it has)
* `indegree` -- the indegree of this node (how many incoming edges it has)
* `incoming_vectors` -- the incoming edges to this node
* `outgoing_vectors` -- the outgoing edges from this node

### Functions

* `connect_to(other_node)` -- creates a vector from this node to another node
* `connect_from(other_node)` -- creates a vector from another node to this node
* `transmit(meme, other_node)` -- creates a transmission of the given meme from this node to another node
* `broadcast(meme)` -- creates transmission of the given meme to all connected nodes
* `has_connection_to(other_node)` -- whether this node has a vector to another node
* `has_connection_from(other_node)` -- whether this node has a vector from another node

## Vector

### Attributes

* `origin_uuid` -- the UUID of the origin node
* `origin` -- the origin node
* `destination_uuid` -- the UUID of the destination node
* `destination` -- the destination node

### Functions

## Meme

### Attributes

### Functions

## Transmission

### Attributes

### Functions