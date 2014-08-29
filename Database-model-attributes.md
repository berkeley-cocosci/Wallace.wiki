## Node

### Attributes

* `uuid` -- the unique identifier of the node, which is generated automatically on creation.
* `type` -- the type of the node, which allows for custom models to inherit from the `Node` class. By default, the value is `'base'`.
* `creation_time` -- the time the node was created. This is set automatically on creation.
* `memes` -- the memes that were created by this node.
* `outdegree` -- the outdegree of this node (how many outgoing edges it has)
* `indegree` -- the indegree of this node (how many incoming edges it has)

### Functions

* `connect_to`
* `connect_from`
* `transmit`
* `broadcast`
* `update`
* `has_connection_to`
* `has_connection_from`

## Vector

### Attributes

### Functions

## Meme

### Attributes

### Functions

## Transmission

### Attributes

### Functions