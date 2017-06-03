# Transaction Module

Transactions module has the capacity to generate deltas.  It requires a delta generator for each object type needing to be encoded transactionally.

For communication the transactional serialization, the append-only data structure, is important when working with ACID state changes. You have event loop, each loop triggers a set of changes fully.  Transactions allows a set of changes in parallel, with the ability to roll back one depending on how another went. All depend on the Commit.  Asynchronous distributed computing is error-prone, we are taking the details away from the individual programmer.  Distributed databases have been doing this orthogonal persistence for a while. Preserving the state of the VM as a failure recovery mechanism allows us to treat the VM as though it was a database.  Can use the techniques that database systems have developed over time, such as ACID, and now D-ACID.

Consensus on commit.  

### Proof of Commit

Hash
Linked chain where each item is pointing to the previous one.  Horizontal where transaction, triggering transaction, connected across multiple transactions in multiple VMs.  One transaction may trigger multiple transactions in multiple VMs. Remote reference.  
In transaction log record reference, and triggering object. Sending a reference to the remote VM, proof or hashed reference, know that it belongs to the original object.
part of distribution contract





## Remote Distributed objects
