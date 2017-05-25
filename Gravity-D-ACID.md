# D-ACID
D-ACID is one particular data structure which can be created with the Gravity primitives, which is necessary for the [[Distributed Exchange|Gravity-Distributed-Exchange]].

Commit guarantee that should be fast, verifiable. Can be disclosed selectively to a third party in case of dispute for verification.  Verifier can determine which is the corrupted node and take corrective action.

Single VM, transition from one state to another, done.  Remote object in a VM, must be able to extend the data structure that describes the state change. Don't want to share state directly, but want a record that can be verified by a third party. Proof is by linking our transactions somehow. Same way link to previous transaction locally in a logchain, but encode the remote reference to a transaction on a remote VM into the hash of your remote object's current state in the logchain. Encodes the relationship in a verifiable way: if a third party were to have access to the full state of both VMs, it could verify the dependency chain and that the correct actions were taken, and who was the progenitor of each state change.

triggering transaction: Where the propagation starts.  VM with remote object reference has capability to mutate the state in some way.  The mutate function changes local state, and then triggers the other VM with which we have a distribution contract. 
