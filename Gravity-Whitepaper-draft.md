
# Gravity
**A resilient, interoperable, distributed computing platform.**

# Table of Contents
1. [Introduction](#introduction)
2. [General Design Principles](#general-design-principles)
3. [Concepts](#concepts)
4. [Gravity Core](#gravity-core)
5. [The Gravity Network](#the-gravity-network)
6. [Gravity Host Fabric](#gravity-host-fabric)
6. [Timing and Randomicity](#timing-and-randomicity)
7. [Consensus](#consensus)
8. [Verification](#verification)
9. [The Gravity Public Contract](#the-gravity-public-contract)
10. [The Gravity Economic Logic](#the-gravity-economic-logic)
11. [Examples](#examples)
12. [References](#references)
13. [Contact](#contact)

## Introduction:

This White Paper presents Gravity, a distributed computing architecture for blockchains that emphasizes both resilience and interoperability.


## Design Principles

There are a number of design principles that guide the design and development of Gravity.

* Resilience - Mechanisms exist to enable recovery from attacks and faults.
* Interoperability - VMs can support many contract languages, blockchain protocols.
* Modularity - VM modules are pluggable - choose contract languages, protocols, consensus mechanisms, and more.
* Adaptability - VMs can be upgraded via a consensus mechanism, and most modules can be configured at a high level.
* Contract-centric - As much logic as possible can be controlled via smart contract.
* Rights-centric - Security is based on access rights through a capability-oriented fabric.
* Least necessary participation - Not everyone needs to verify each transaction, or participate in every decision, or run every contract.  It is possible in Gravity to make trade-offs between scalability, benefit, and cost at many levels.

## Computation

### History of the World Computer

Bitcoin introduced blockchain technology and cryptocurrency to the world.  It created a decentralized network of trust, optimized for resiliency, verifiability, and anonymity.  Ethereum then built upon the consensus-based decentralized architecture of Bitcoin, adding a Turing complete scripting language with which to build applications.  Both of those models are fundamentally based on the same computing platform, a "World Computer", run by every node on the network, processing every line of application code run by every application in the system.  This replication has tremendous benefits in terms of transparency and fault tolerance.

However, the World Computer architecture introduces redundancies and limitations that can be inconvenient and inefficient for many applications.  Smart contract-based applications have become varied enough so as to benefit from more flexibility than the World Computer architecture typically offers.  Smart contract authors often go to great lengths to deal with transaction characteristics such as high cost, low consensus speed, and two way pegging to other blockchains or private systems.

### World Computer - meet World Computing Fabric

Instead of a World Computer implementation, Gravity offers a platform for building interoperating networks of decentralized computers - a World Computing Fabric architecture.  A World Computing Fabric, as we will describe, is a modular, object capability-oriented architecture for building resilient, verifiable networks of virtual machines.

The modularity of the Gravity platform will offer more flexibility to developers and users than existing blockchain based platforms, and will enable the application domain of smart contracts to grow into spaces it cannot today.  The fine-grained capabilities-oriented architecture of the Gravity platform will encourage developers to reason explicitly about authority, rather than accounts, identity, or other less tractable security concepts.

Lets take an example to illustrate a few differences between the World Computer and the World Computing Fabric architectures.

In a public decentralized crypto-ledger contract implementing a currency, we may understand the wallets as private agents that are part of the network. Implementing this wallet in a public platform, would be impossible due to the inability to store unencrypted secrets, such as the private keys required to interact with public ledger contract.  So we see users either running a client locally with the private key, or trusting a centralized web application to manage private keys on their behalf.

However, implemented in Gravity script, a wallet application, can run on a private VM, and store secrets (such as a private key), and keep an unforgeable, verifiable record of its transactions, and even be replicated to a certain degree to retain high availability properties. For the wallet application to gain access (and authority) to the public ledger resources, it must first be granted a capability. To participate in the network, the wallet may open an empty account (i.e. a purse) on this ledger, and receive a capability allowing it to receive and send tokens. Notably, you *don't* tell the Gravity Host Fabric that your wallet application may assume an account identity or a user identity.

In this private agents to public contract network, the creation and distribution of the wallets may also be part of a fully verifiable lifecycle.

Continuing with this example, to send money to a vendor from your wallet, will most likely communicate with that vendor over a public network.  A script called the Gravity Public Contract defines the operation of a Gravity VM that participates in the Gravity Public Network.  The Gravity Public Contract contains the economic and governance logic required for collaboratively bootstrapping, maintaining, and evolving Gravity as a public common.  To send money to the vendor, you would authorize your wallet to create and transmit a transaction to the Gravity Public Network through a VM that is running the Gravity Public Contract.

### Gravity VMs

VMs in Gravity are modular.  When a VM is instantiated on a host, it loads modules according to its configuration.  If the need arises for modules that enable a Gravity VM to participate in a different, pre-existing blockchain system, then that module could be written and used.  The host running the VM would install the module, injecting a specific capability to interact outside the VM.

[[https://raw.githubusercontent.com/wiki/Mindonaut/Agoric/images/vmstack.png|alt="Gravity VM Stack"]]

VMs in Gravity can be distributed.  When a parent Gravity VM spawns a child VM, that parent can specify a way for other nodes in the network to participate in running its child VM (a "distribution contract").  The parent VM can define the network topology, consensus mechanism for transactions, and the payment mechanism for nodes who provide value by contributing resources by running the child VM.

[[https://raw.githubusercontent.com/wiki/Mindonaut/Agoric/images/distribute_vms.png|alt="VM Distribution"]]

## State


### ACID transactions.
Gravity utilizes a transactional concurrency control model, leveraging on software transactional memory, that extends that of cooperating event loops inherent on asynchronous, event driven architectures. This allows the abstraction of object locality, where both remote and local objects are treated equally, relieving the developer from the inherent risks of asynchronous and distributed application development such a race conditions. This is how ACID properties are enabled on a VM.

Atomicity: Gravity groups under one transaction the state changes involving certain asynchronous operations, such as interactions with asynchronous objects, enabling transactional atomicity. This is particularly useful when
Consistency:It is provided by the underlying VM guarantees that all transactions correctly and deterministically.
Isolation: To avoid locking between transactions Software transactional memory is utilized. By keeping track of the objects that a transaction has read from and written to, the transaction manager can allow multiple transactions involving asynchronous operations to be executed concurrently.
Durability: When a transaction completes, the transaction manager notifies the orthogonal persistence module (required to store object capabilities across VM restarts) to commit the new state of the VM to permanent storage.

By default, If a transaction fails to complete as whole, it will rollback, automatically returning the VM back to the pre-transaction state, relieving the developer from doing it manually. The VM’s transaction API, gives the developer control over what to do when an error occurs.

The transaction object
The transaction object encodes the delta between two states of a VM. It is useful for both real time verification, and auditing processes, but also to revert, or synchronize two or more VMs to the same state. Within a transaction we keep track of the objects that were read, and the objects that were written, providing the STM subsystem the information it needs in order to coordinate which transactions can proceed concurrently and which ones need to wait for another transaction to finish.

The transaction objects, may be stored as part of a VM state, making the VM auditable, or can be send over the wire to enable VM replication. See replication contracts.

### Blockchains and beyond: Distributed, verifiable data structures.

Truly unleashing the power behind Blockchains.
Gravity adds low level cryptographic primitives to the language, where objects may be hashed, signed, or encrypted. This is done by appending the additional metadata to the object required for each cryptographic operation. These operations are:

Object signing: Allows us to verify the author of an object.
Object hashing: Makes objects verifiably immutable - unforgeable.
Object Reference blinding: Allows verification of an object’s identity, without revealing their contents.
Object encryption: Allows only the desired parties to be able to access the contents of an object.

When this operations are combined with remote and mobile objects, a world of exciting possibilities opens up.

Blockchain as an unforgeable linked list.
Under this paradigm, a blockchain data structure, can be described as linked list, where each element of the list is a batch of transactions records, and each batch element holds an unforgeable reference to the previous batch. Such a data structure can be implemented in an object oriented language, where the metadata of each object on this list, marks it as immutable and makes such operation verifiable by including a hash generated from the object’s (serialized) representation.

[add graphic here]

A verifiably immutable VM transaction log.
With these primitives we can easily make a verifiably immutable (unforgeable) transaction log. We may associate each new transactions as a linked list, where each new transaction object holds a reference to the previous transaction object, and then is made immutable. The low level cryptographic primitives allow for both the creation and verification of the unforgeability of each transaction object.

[add graphic here]

An exciting possibility: Unforgeable distributed transaction logs
These data structures get really interesting when utilized to associate the transaction set involved in one distributed transaction. A distributed transaction occurs when, initiated by the triggering transaction, a VM exercises an object capability of remote VM with a distinct state, starting another transaction on such VM. To create a non forgeable record of all state-changes for a distributed transaction, we simply associate each transaction object with the remote triggering VM transaction object, and make such objects verifiably immutable. This data structure allow us to trace and audit all the state changes across a distributed transaction.

This process implies a protocol, where the remote VM, at the end of the transaction, must send a reference to its proposed transaction object, but why stop there if we can implement distributed atomic commits. Gravity shines when implementing protocols, so let’s describe an example by implementing Distributed Acid transactions.



### Privacy

A VM has a data structure that can be partially or wholly encrypted, allowing for copies to be decrypted partially or wholly, when signed by the number of parties required.  Therefore, when distributed, the VM can be partially unlocked for participants.  The VM data structure is self-referential - it contains its history and ownership - which cannot be modified without its parent's signature.

## Protocol

Any software interface can be viewed as a contract.  Software provides and communicates an interface, optionally guaranteeing its behavior when used.  When that interface is used, both sides can expect a result based on the information available.  A smart contract is typically well-defined and source-available.  It can usually be forked and changed to meet future needs.

Gravity places what would be considered core functionality in most other blockchain systems into contracts.  This makes Gravity easier to understand, modify, and extend than previous blockchain systems.

### Distribution Contracts

Sometimes, a VM is distributed so that it can be run in a decentralized manner.  A VM is distributed to those nodes that agree to abide by the terms of distribution - the network, consensus, and payment policies.  The participants in this new network sign their consent, and receive the VM.  Future transactions must be signed and are verified via the consensus mechanism agreed upon.

The contract may be fully replicated across nodes or, for instance, the data in the contract may be sharded across participating nodes for optimized storage and retrieval of larger amounts of data. For full verifiability, the entire state and history of a contract may be replicated by a network of participating agents. The history is Merkle hash secured to ensure it is consistent and unforgeable.

#### Replication Contract

One of the simplest and most useful distribution contract is the replication contract.  Consistency between agents is achieved by using transactions, in this case D-ACID style transactions with a 2-phase commit.  Any level of rollback is possible since the entire history of the contract is available on each node, although practically it is limited to uncommitted transactions.

### Consensus Contracts

The consensus layer is implemented as a contract, and interpreted by the VM.  A consensus contract defines the method for achieving consistent state transitions. The Gravity consensus algorithm is not fixed, but can be swapped for the best algorithm for a given purpose.  It can be optimized for an environment with imperfect connectivity and possibly buggy or adversarial nodes, a controlled environment of trusted nodes, or anywhere within this spectrum. A "traditional" Proof of Work algorithm, in which all VMs participating rely on miners and know the state of all transactions, can be used when appropriate.

A Proof of Stake algorithm module will be included by default for use on the Gravity Public Network.  A Proof of Authority algorithm will be included as well, as that is simpler and more efficient for use in private networks.

In Gravity, contracts can be private - only the parties to a contract need take part in the verification and replication process.

### Verification Contracts

Verification of a function call that triggers a state transition in a contract can be accomplished by spawning a VM at the last known good state, running the function on the local VM, and comparing the resulting state to the original.  Execution of contract code must be deterministic to allow for external verification in this manner.

#### Dispute Resolution

A distributed contract may implement a dispute resolution clause.  Any node can claim a dispute, and the contract will trigger a third-party verifier that has capabilities according to the contract.  The verifier determines which is the corrupted node and initiate a corruption recovery procedure to synchronize the state. In the case of a blockchain-like data structure and replication contract, this would be the longest chain rule.

### Agents, Agencies, and Capabilities

Understanding a capabilities-oriented architecture is important for understanding the design decisions behind Gravity.  The Gravity Host Fabric is a capabilities fabric, which requires explicit capabilities to be granted for all resource access between any objects running on the fabric.

You can think of a capability as access to a portion of an API service.  A parent node spawning a child has all capabilities on that child.  A child node may transmit any of its capabilities to other nodes.

Any contract, running on a VM, that offers a service to a network, is an agent.  Agents, therefore, are simply contracts that offer some capability through the Gravity Host Fabric.

Agencies are groups of agents that appear as one to some other entity.  It is expected that private networks of Agents will exist as an Agency, offering a single representative interface to other networks (such as the Gravity Public Network).  A staking pool could form an Agency to stake tokens in a Proof of Stake consensus network, for instance.

### Protocol Communication

Protocols in Gravity are transmittable. The ability to communicate all of the information necessary to interact with a remote contract API automatically in a well-defined format is key.  What this allows in distributed systems programming is similar to the innovation of interchangeable parts in the industrial revolution.  Anyone who has hand-crafted a set of service objects to interface with a particular company’s public API may well appreciate this metaphor.  With this coordination mechanism, the built-in transmittable authorization of object capabilities and the ability to transmit API types and specifications, not only is the manual work of interoperation eliminated, but we are able to create higher-order abstractions that make interoperating with multiple remote heterogeneous contracts nearly as straightforward as programming to a local library.

### Remote Access Objects

When accessing a capability through the computational fabric, the local contract accesses the current state of the remote contract and the set of possible API calls as typed, serialized data.  This information is deserialized in the local VM as a simple object.  To make an API call with this object, the programmer calls the appropriate method on this object, which appears as a normal, synchronous function call. It is actually asynchronously sending a message with the capability bearer token to the API.  This can trigger a state transition, which will initiate a transaction that resolves according to the D-ACID semantics. If the programmer requires specific knowledge of the remote contract's network location, access to the actual cryptographic capability token, or any other implementation details behind the abstraction, a set of reflection methods is provided on the object.

## Concepts

### Shared, Spawned, and Distributed VMs

In the World Computer model, every node in the network participates in the same computations, and shares state.  Duplication of work is required to maintain the state of the system.  Gravity allows for the creation of VMs that are shared only between the parties to a given contract.  In most cases, this is all that is necessary for the successful execution of a contract.  In the simplest cases, only one VM needs to run a contract.

VMs can also be spawned, that is: a VM can create child VMs.  Depending on how its parent configured it, any VM can offer communications capabilities to any other nodes in its network(s).  This allows for very flexible network architectures.  VMs can also be distributed, that is: a child VM can be distributed, in whole or in parts, to any number of network nodes, in order that they may participate in the consensus, network, and payment policies the parent defined for that node.

Through VM spawning, private networks of VMs can be constructed and represented on other networks of Gravity VMs by their ultimate parent, forming an “Agency”.

## Gravity Core

Contract languages, persistence backends, and consensus algorithms can be configured as plugins to a VM before launch.

The default consensus module is included with the VM as well.  The proposed default consensus model for the Public Network is Proof of Stake via Secure BFT.

Like Bitcoin and Ethereum, Gravity provides a mechanism for persisting the state of a VM across the network.  The Gravity Public Net creates a blockchain using the default Gravity Public Blockchain persistence module.  This persistence module is also responsible for failure recovery.

To support in the functionality of the Persistence module, Gravity Core will include a DACID module ( Gravity DACID ) and serialization codecs.

### Extending Gravity Core

Although certain functionality is required to participate in the Gravity Public Net, any VM module can be replaced prior to runtime, allowing developers to build their own network that plays by their rules.

Developers are encouraged to write their own protocol bridges - http will be available at launch.  Smart Contracts are not restricted from communicating with external systems, as with Ethereum and Bitcoin.  A developer could write their own Ethereum or Bitcoin protocol bridge, for instance - or a bridge from their own blockchain to the Gravity Public Net.  This is the main vector for non-local side effects in the execution of a contract, so caution must be exercised about which protocol bridges to provide to the local Gravity node.

## The Gravity Network

Any Gravity network starts with one VM.  This node may run the Gravity Public Contract, which defines much of the blockchain platform functionality.  From there, that first VM can allow new VMs to join the network, or it can spawn new VMs, joining them to the network.

Any number of network architectures can be created with these basic capabilities.

Flexible network capabilities make it possible to create your own topology, consensus algorithm, and failure recovery methods.

For some applications, you want speed above all else.  For other applications you may want to sacrifice speed for redundancy, recoverability, and verification.

The choice of network topology, consensus algorithm, business logic, and persistence layers allow developers to create predictable outcomes in their Gravity networks.  In some cases, certain characteristics of a network application can be formally verified, given this level of control.

### Privacy in Gravity Networks

The ability to create private networks with capabilities on the Gravity Public Network offers additional firewalling for private data that is anticipated to be useful.

### Gravity Host Fabric

Rather than run Gravity VMs on bare hardware, we will build Gravity Host Fabric to run them.  The Host Fabric abstracts away the base operating system, allocates resources, and implements a capabilities-oriented infrastructure in which Gravity VMs may run.

[[https://raw.githubusercontent.com/wiki/Mindonaut/Agoric/images/host_fabric.png|alt="Host Fabric"]]


## The Gravity Public Contract

The Gravity Public Contract is a framework for building Gravity networks.  The essence of a functioning blockchain is defined in it, including all governance mechanisms.

The Gravity Public Contract can be extended and modified, or used out of the box with the default VM language layer.

Gravity VMs that run the Gravity Public Contract can participate in the Gravity Public Network.

More on the Gravity Public Contract here: LINK NEEDED

## The Gravity Economic Logic

The Gravity Economic Logic defines the incentivization structure for development of the Gravity Public Network.  This is under development and is tied to the development of the Economic Space Agency program.

More on the Gravity Economic Logic here: LINK NEEDED


## Examples


## References

TODO - we need more references for the claims and history

[Economic Space Agency Website](http://ecsa.io)

[Gravity VM API](https://quip.com/lntQAAb1OPlh)

#### Capabilities

[What are Capabilities?](http://habitatchronicles.com/2017/05/what-are-capabilities/)

[Capability Myths Demolished](https://blog.acolyer.org/2016/02/16/capability-myths-demolished/)

[Robust Composition - Towards a Unified Approach to Access Control and Concurrency Control
](http://www.erights.org/talks/thesis/markm-thesis.pdf)

#### History

[Ethereum Frontier Guide](https://ethereum.gitbooks.io/frontier-guide/content/ethereum.html)

[Bitcoin Whitepaper](https://bitcoin.org/bitcoin.pdf)

[Smart Contracts](http://www.erights.org/smart-contracts/index.html)

## Contact

Please contact the [Economic Space Agency](http://ecsa.io) to get involved.













