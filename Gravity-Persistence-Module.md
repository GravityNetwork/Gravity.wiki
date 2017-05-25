# Gravity Persistence Module

First module to utilize KV store / memory representation of the state.
Parallel to the object graph, list-like representation in memory.

Persistence module extends native handler with serialization / deserialization.  Once you have two serialized data structures, to encode it in our append-only data structure, we need to generate an efficient delta, the method of which is specific for each basic type of object.
