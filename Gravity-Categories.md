# Categories


## Serialization
* KV Store & Metadata

## Replication
### Network transfer of objects: giving control to remote VM

## Synthetic Trust Boundaries
* Distributed VM. Any VM is a trust boundary
* VMs running inside replicated VM can trust each other



# Modules

## Object Handler Architecture

## Transaction Module

Transactions module has the capacity to generate deltas.  It requires a delta generator for each object type needing to be encoded transactionally.

For communication the transactional serialization, the append-only data structure, is important when working with ACID state changes. You have event loop, each loop triggers a set of changes fully.  Transactions allows a set of changes in parallel, with the ability to roll back one depending on how another went. All depend on the Commit.  Asynchronous distributed computing is error-prone, we are taking the details away from the individual programmer.  Distributed databases have been doing this orthogonal persistence for a while. Preserving the state of the VM as a failure recovery mechanism allows us to treat the VM as though it was a database.  Can use the techniques that database systems have developed over time, such as ACID, and now D-ACID.

Consensus on commit.

### Proof of Commit

Hash
Linked chain where each item is pointing to the previous one.  Horizontal where transaction, triggering transaction, connected across multiple transactions in multiple VMs.  One transaction may trigger multiple transactions in multiple VMs. Remote reference.
In transaction log record reference, and triggering object. Sending a reference to the remote VM, proof or hashed reference, know that it belongs to the original object.
part of distribution contract


### Remote Distributed objects


## Distribution Module

## Persistence Module

First module to utilize KV store / memory representation of the state.
Parallel to the object graph, list-like representation in memory.

Persistence module extends native handler with serialization / deserialization.  Once you have two serialized data structures, to encode it in our append-only data structure, we need to generate an efficient delta, the method of which is specific for each basic type of object.


## Safe Module
* Confinement

## Secure Module
* Cryptography

## Replicated Module

## Multilingual Module

## Concurrent Module
* Hides asynchronicity


# Apps

## D-ACID
D-ACID is one particular data structure which can be created with the Gravity primitives, which is necessary for the [[Distributed Exchange|Gravity-Distributed-Exchange]].

Commit guarantee that should be fast, verifiable. Can be disclosed selectively to a third party in case of dispute for verification.  Verifier can determine which is the corrupted node and take corrective action.

Single VM, transition from one state to another, done.  Remote object in a VM, must be able to extend the data structure that describes the state change. Don't want to share state directly, but want a record that can be verified by a third party. Proof is by linking our transactions somehow. Same way link to previous transaction locally in a logchain, but encode the remote reference to a transaction on a remote VM into the hash of your remote object's current state in the logchain. Encodes the relationship in a verifiable way: if a third party were to have access to the full state of both VMs, it could verify the dependency chain and that the correct actions were taken, and who was the progenitor of each state change.

triggering transaction: Where the propagation starts.  VM with remote object reference has capability to mutate the state in some way.  The mutate function changes local state, and then triggers the other VM with which we have a distribution contract.


## Gravity Library

## Distributed Exchange


## Gravity Market Contract
* economic logic between hosts, users, and developers
* requires fabrics
* emergent, distributed application
* can expand outside gravity VM -- all the hosts or users are choosing to create traders and trading agreements to create emergent distributed exchange
* substitute for central ledger
* distributed at the logical level too: emergent list of assets
* Gravity Market Logic paper

## Gravity Distributed VM
* one kind of replication contract
* Everything within it is verified / trustable
