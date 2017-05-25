## Categories

### Defining the basic space, elements

#### Fabric
* Collection of all VMs talking to each other
* Computing fabric

### Distributed Verifiable Data Structures
* Logchain
* Emulating verifiable etc. aspects of blockchain

### Distributed Consensus
* Consensus is not of a shared state, it is a linked set of distinct state changes.

### Serialization
* KV Store & Metadata

### Replication
#### Network transfer of objects: giving control to remote VM

### Synthetic Trust Boundaries
* Distributed VM. Any VM is a trust boundary
* VMs running inside replicated VM can trust each other





## Modules

### Object Handler Architecture

### [[Transaction Module|Gravity-Transaction-Module]]

### Distribution Module

### [[Persistence Module|Gravity-Persistence-Module]]

### Safe Module
* Confinement

### Secure Module
* Cryptography

### Replicated Module

### Multilingual Module

### Concurrent Module
* Hides asynchronicity

## Apps

### [[D-ACID|Gravity-D-ACID]]


### Gravity Library

### [[Distributed Exchange|Gravity-Distributed-Exchange]]


### Gravity Market Contract
* economic logic between hosts, users, and developers
* requires fabrics
* emergent, distributed application
* can expand outside gravity VM -- all the hosts or users are choosing to create traders and trading agreements to create emergent distributed exchange
* substitute for central ledger
* distributed at the logical level too: emergent list of assets
* Gravity Market Logic paper

### Gravity Distributed VM
* one kind of replication contract
* Everything within it is verified / trustable
