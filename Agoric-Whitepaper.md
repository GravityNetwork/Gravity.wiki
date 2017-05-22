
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


## Status

As of this writing, this paper provides a design overview without diving deeply into technical detail and corner cases.

We are looking for feedback that will challenge us to explain design decisions as specifically as possible.

## Introduction:

This White Paper presents Gravity, a distributed computing architechture for blockchains that emphasizes both resilience and interoperability.

### History of the World Computer

Bitcoin introduced blockchain technology and cryptocurrency to the world.  It created a decentralized network of trust, optimized for resiliency, verifiability, and anonymity.

Ethereum built upon the consensus-based decentralized architecture of Bitcoin, adding a turing complete scripting language with which to build applications.

Both of those models are fundamentally based on the same computing platform, a "World Computer", run by every node in the network, processing every line of application code run by every application in the system.  This replication has tremendous benefits in terms of transparency and fault tolerance (including detecting byzantine node behavior).

However, the World Computer architecture introduces redundancies and limitations that can be inconvenient in many applications.  Smart contract-based applications have become varied enough so as to benefit from more flexibility than the World Computer architecture typically offers.  Smart contract authors often go to great lengths to deal with transaction characteristics such as high cost, low consensus speed, and two way pegging to other blockchains or private systems. 

The runaway success of Bitcoin and Ethereum has also exposed opportunities to benefit from a more modular architecture.  Both networks are feeling growing pains when scaling, and upgrading the networks to overcome this and other issues has often been painful.

### World Computer - meet World Fabric

Instead of a World Computer implementation, Gravity offers a platform for building networks of decentralized computers - a World Fabric architecture.  A World Fabric, as we will describe, is a modular, capabilities-oriented architecture for running virtual machines and building networks.

The fine-grained modularity of the Gravity platform will offer more flexibility to developers and users than existing blockchains, and will enable the application domain of smart contracts to grow into spaces it cannot today.

The capabilities-oriented architecture of the Gravity platform will encourage developers to reason very explicityly about authority, rather than accounts, identity, or other less tractable security concepts. 

Lets take an example to illustrate a few differences between the World Computer and the World Fabric architectures.  

A wallet application, implemented in Gravity Script, can run on a private VM, store secrets (such as a private key), and reflect on itself so that it knows who ran it.  In a public network with only public data, you cannot store unencrypted secrets.

When the wallet application wants to access any resource, it must first be granted a capability. When running on the Gravity Host Fabric on your computer, you can tell the Gravity Host Fabric that your wallet application should open your wallet, granting it that capability.  Notably, you *don't* tell the Gravity Host Fabric that your wallet application may assume an account identity or a user identity.

You can also tell the Gravity Host Fabric that that same wallet application can spawn more VMs, using any network architecture you define.  Some of those VMs might connect to the Gravity Public network, and some might remain private and connect to web2 services (via an HTTP module).  In a World Computer scenario, you are generally limited to a single network architecture.

Continuing with this example, to send money to a vendor from your wallet, you probably want to communicate with that vendor over a public network. 

A script called the Gravity Public Contract defines the normal operation of a Gravity VM that participates in the Gravity Public Network.  The Gravity Public Contract contains the economic and governance logic required for collaboratively bootstrapping, maintaining, and evolving Gravity as a public common. 

To send money to the vendor, therefore, you would need to authorize your wallet to create a transaction through the Gravity Host Fabric that sends money to the vendor.  You wallet would then exercise that capability.  Finally (and possibly in the same step), you would authorize your wallet to communicate that transaction to the Gravity Public Network througbh a VM that is running the Gravity Public Contract.  Money sent.

A few notes about Gravity VMs before we conclude:

VMs in Gravity are modular.  When a VM is instantiated on a host, it loads the modules it was configured to load.  If the need arose for modules that enabled an Gravity VM to participate in a different, pre-existing blockchain system, then those modules could be written and used.

[[https://raw.githubusercontent.com/wiki/Mindonaut/Agoric/images/vmstack.png|alt="Gravity VM Stack"]]

VMs in Gravity are extensible. The Gravity Public Contract is written for the default language module of the Gravity VM, Secure ECMAScript (SES).  Additional language modules could be written to support other languages.

VMs in Gravity can be distributed.  When a parent Gravity VM spawns a child VM, that parent can describe a way for other nodes in the network to participate in running its child VM.  The parent VM can define the network topology, consensus mechanism for transactions, and the payment mechanism for nodes who provide value by contributing resources by running the child VM.

[[https://raw.githubusercontent.com/wiki/Mindonaut/Agoric/images/distribute_vms.png|alt="VM Distribution"]]

## General Design Principles

There are a number of general design principles that guide the design and development of Gravity.

* Resilience - Mechanisms exist to enable recovery from attacks and faults.
* Interoperability - VMs can support many contract languages, blockchain protocols.
* Modularity - VMs modules are pluggable - choose contract languages, protocols, consensus mechanisms, and more - at VM startup.
* Adaptability - VMs can be upgraded via a consensus mechanism, and most modules can be configured at a high level.  
* Contract-centric - As much logic as possible can be controlled via smart contract.
* Rights-centric - Everything is accessed based on access rights, not ownership.
* Least necessary participation - Not everyone needs to verify each transaction, or participate in every decision, or run every contract.  It is possible in Gravity to make trade-offs between scalability, benefit, and cost at many levels.

## Concepts:

### Contract-centricity

Any software interface can be viewed as a contract.  Software provides an interface, optionally guaranteeing its behavior when used.  When that interface is used, both sides can expect a result based on the information available.

A smart contract is typically well-defined and source-available.  It can usually be copied and changed to meet future needs.

Gravity places what would be considered core functionality in most other blockchain systems, into contracts, written in secure ECMAscript.  This makes Gravity easier to understand, modify, and extend than previous blockchain systems.

In Gravity, contracts can be private - only the parties to a contract need take part in the verification and replication process.

### Shared, Spawned, and Distributed VMs

In the World Computer model, every node in the network participates in the same computations, and shares state.  Duplication of work is required to maintain the state of the system.

Gravity allows for the creation of VMs that are shared only between the parties to a given contract.  In most cases, this is all that is necessary for the successful execution of a contract.  In the simplest cases, only one VM needs to run a contract.

VMs can also be spawned, that is: a VM can create child VMs.  Depending on how its parent configured it, any VM can offer communications capabilities to any other nodes in its network(s).  This allows for very flexible network architectures.

VMs can also be distributed, that is: a child VM can be distributed, in whole or in parts, to any number of network nodes, in order that they may participate in the consensus, network, and payment policies the parent defined for that node.

Through VM spawning, private networks of VMs can be constructed and represented on other networks of Gravity VMs by their ultimate parent, forming an “Agency”.

### Agents, Agencies, and Capabilities

Understanding a capabilities-oriented architecture is important to understanding the design decisions behind Gravity.  The Gravity Host Fabric is a capabilities fabric, which requires explicit capabilities to be granted for all resource access between any objects running on the fabric.

You can think of a capability as access to a portion of an API service.  A parent node spawning a child has all capabilities on that child.  A child node may have the capability to offer services to other nodes.  

Any contract, running on a VM, that offers a service to a network, is an agent.  Agents, therefore, are simply contracts that offer some capability through the Gravity Host Fabric.  

Agencies are groups of agents that appear as one to some other entity.  It is expected that private networks of Agents will exist as an Agency, offering a single representative interface to other networks (such as the Gravity Public Network).  A staking pool could form an Agency to stake tokens in a Proof of Stake consensus network, for instance.

### Revoker Pattern and Strong Typing

It is expected that many capabilities in the Gravity Host Fabric will be granted through a revoker.  The revoker pattern grants a capability from one process to another through a revoker.  The revoker can later be shut down to remove that capability.

[[https://raw.githubusercontent.com/wiki/Mindonaut/Agoric/images/revoker.png|alt="Capability Revocation"]]

A more in depth treatment of revocation will address partial revocation, or attenuation of capabilities, in a later version of this document

Capabilities cannot be treated as data, and will be typed.

## Gravity Core

The codebase for the Gravity VM and all of the basic modules required to run the Gravity Public Contract is known as Gravity Core.

The Gravity VM is written in Javascript and runs on the Gravity Host Fabric.  

Contract languages, persistence backends, and consensus algorithms can be configured as plugins to a VM before launch.  

The networking and crypto modules will be written in C (most likely), and configurable via Gravity Scripts.

The VM interprets scripts as per its language module.  SES is the default language layer, in which Gravity Scripts will be written.  Gravity APIs will be available to Gravity Scripts via the language module.  

It is expected that additional languages other than SES will be transpiled into SES via their own language module.

The default consensus module is included with the VM as well.  The proposed default consensus model for the Public Network is Proof of Stake via Secure BFT.

Like Bitcoin and Ethereum, Gravity provides a mechanism for persisting the state of a VM across the network.  The Gravity Public Net creates a blockchain using the default Gravity Public Blockchain persistence module.  This persistence module is also responsible for failure recovery.

To support in the functionality of the Persistence module, Gravity Core will include a DACID module ( Gravity DACID ) and serialization codecs.

Gravity scripts are reflective by default - they can identify their VM, their VMs parent, and their history. 

[TODO - need a whole section on gravity script, or a link to another paper]

### Extending Gravity Core

Although certain functionality is required to participate in the Gravity Public Net, any VM module can be replaced prior to runtime, allowing developers to build their own network that plays by their rules.

Developers are encouraged to write their own protocol bridges - http will be available at launch.  Smart Contracts are not restricted from communicating with external systems, as with Ethereum and Bitcoin.  A developer could write their own Ethereum or Bitcoin protocol bridge, for instance - or a bridge from their own blockchain to the Gravity Public Net.

## The Gravity Network

Any Gravity network starts with one VM.  This node may run the Gravity Public Contract, which defines much of the blockchain platform functionality.  From there, that first VM can allow new VMs to join the network, or it can spawn new VMs, joining them to the network.

Any number of network architectures can be created with these basic capabilities.

Flexible network capabilities make it possible to create your own topology, consensus algorithm, and failure recovery methods.  

For some applications, you want speed above all else.  For other applications you may want to sacrifice speed for redundancy, recoverability, and verification.

The choice of scripting language, network topology, consensus algorithm, business logic, and persistence layers allow developers to create predictable outcomes in their Gravity networks.  In some cases, certain characteristics of a network application can be formally verified, given this level of control.

### Privacy in Gravity Networks

The ability to create private networks with capabilities on the Gravity Public Network offers additional firewalling for private data that is anticipated to be useful.  

[TODO need a diagram here]

### Gravity Host Fabric

Rather than run Gravity VMs on bare hardware, we will build Gravity Host Fabric to run them.  The Host Fabric abstracts away the base operating system, allocates resources, and implements a capabilities-oriented infrastructure in which Gravity VMs may run.

[[https://raw.githubusercontent.com/wiki/Mindonaut/Agoric/images/host_fabric.png|alt="Host Fabric"]]

As has become a pattern, by decomposing the Gravity Fabric from the Gravity VM, we separate concerns, allow migrations to take place, and ease upgrades.

[TODO - might need further explanation of how resources are allocated, etc. ]

[TODO - we could use a better explanation of the upgrade path for the fabric and the vms]

## Timing and Randomicity

It is desired to have true randomicity and reliable timing on Gravity networks.  VMs need the ability to create truly random salts.  Timing consensus is required for transactions.

Your signature is unpredictable.  The hash of the previous transaction is unpredictable.  You could create a random salt out of your signature and the hash of the previous transaction.  N of M nodes (verifiers) need to sign a transaction anyway, so we can take a hash of those N signatures plus the transaction to make a truly random salt.  That salt is available to everyone in the network and no one outside the network.

clock.now() must return the same value on any VMs that interact, regardless of location - this is accomplished by agreeing on the time before each time dependent operation.  If time is too far out of sync, that’s a fault.  You can plug in your own timing module as well.

## Consensus

The consensus layer is implemented as a contract, and interpreted by the VM.  The Gravity consensus algorithm is not fixed, but can be swapped for the best algorithm for a given purpose.  A "traditional" Proof of Work algorithm, in which all VMs participating rely on miners and know the state of all transactions, can be used when appropriate.  

A Proof of Stake algorithm module will be included by default for use on the Gravity Public Network.  A simpler Proof of Authority algorithm will be included as well, as that is the most likely candidate for use in private networks.

## Verification

A request from a public contract is verified by taking that contracts bytecode at the last known good state, and checking that the request exists in the output of that bytecode - simulating the behaviour of the last known good state of the contract.

#### Verification in Distributed Execution

Sometimes, a VM is distributed so that it can be run in a decentralized manner.  A VM is distributed to those nodes that agree to abide by the terms of distribution - the network, consensus, and payment policies.  The participants in this new network sign their consent, and receive the VM.  Future transactions must be signed and are verified via the consensus mechanism agreed upon.

A VM has a data structure that can be partially or wholly encrypted, allowing for copies to be decrypted partially or wholly, when signed by the number of parties required.  Therefore, when distributed, the VM can be partially unlocked for participants.  The VM data structure is self-referential - it contains it's history and ownership - which cannot be modified without it's parents signature.

## The Gravity Public Contract

The Gravity Public Contract is a framework for building Gravity networks.  The essence of a functioning blockchain is defined in it, including all governance mechanisms.

The Gravity Public Contract can be extended and modified, or used out of the box with the default VM language layer.

Gravity VMs that run the Gravity Public Contract can participate in the Gravity Public Network.

TODO More on the Gravity Public Contract here: LINK NEEDED

## The Gravity Economic Logic

The Gravity Economic Logic defines the incentivization structure for development of the Gravity Public Network.  This is under development and is tied to the development of the Economic Space Agency program.

TODO - More on the Gravity Economic Logic here: LINK NEEDED

## Examples

### Example 1: Creating a tree structured network

TODO - NEEDS UPDATE

To build a tree-structured network with two children:

In your javascript vm (i.e. node), you will need to fire up the Gravity VM with the following contract:

    // VM spawning example
    targetVMObject = childrenVms.last();
    selfVM = VM.getCurrentVM();
    urlVM = VM.getVmFromUrl (“http:/...”)
    Url = VM.getCurrentVMUrl();

    targetVMObject.receiveVM(selfVM);

    //
    var script = “var sibblingVM=null; function receiveVM(vm){ sibblingVM =vm  }; module.exports = receiveVM”

    // We create newVM by passing a script defining it’s parameters
    //
    var newVM = new VM(script);

    // How to introduce VMS

    //Script object… function
    //------------------------------------

    var newVmCapabilities = VM.vetCapabilities(newVM);

    var targetVM = VM.getTargetVM(targetVMObject);

    newVmCapabilities.receiveVM(targetVM);


    // How to graft

    // VmA adopts VmB
    // Every block VmB will be checkpointed, hashed, and that hash will be sent to VmA
    // 
    VmA.adopt(VmB)

    //How to Move

    VmZ.abandon(VmB)	

### Example 2: A shared wallet

TODO - Maybe for our salespeople to get 10 dollars per diem out per day and put all sales proceeds in.  This could be offer mini-DAO functionality. 

In this example we will write a script with restricted data and share capabilities with other scripts, allowing them to access the restricted data. 

### Example 3: Interfacing to external services:

TODO - Our shared wallet needs to interact with a marketing service on a node on the Gravity Public Net.  

### Other Example Ideas:

TODO - we should pick the best of these and implement it

  * Need-to-know-basis reporting - from a shared persistence layer
  * Secure Messaging Services
  * Decentralized Version of Let’s Encrypt
  * Token Clearing House 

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

[Smart Contracts - oof. - szabos host went down - need to find original but for now this](http://www.erights.org/smart-contracts/index.html)

## Contact

Please contact the [Economic Space Agency](http://ecsa.io) to get involved! :)




   
    







