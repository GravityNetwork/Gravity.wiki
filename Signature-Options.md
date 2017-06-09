Here are the various things we can do with signatures, along with
references to how computationally expensive the best known
implementations are.

Of particular interest are the `1 of N` and `M of N` schemes. Here are the main questions of interest.
* How tunable is knowledge of the signers' identities?
  * Does the recipient of the signed message know who signed it?
  * Does everyone in the N-person group know?
  * Does some group admin know?
  * Can the rest of the group figure it out?
* Who can do the "tuning" at which time?
  * Is this controllable when setting up the group of signers?
  * Can the signers choose how anonymous they are within the group?
  * Can the level of anonymity be retroactively changed?

## One signer
This is the default use of signatures. Any signature scheme should be
able to do this efficiently as its most basic case. Please
see
[here](https://en.wikipedia.org/wiki/Public-key_cryptography#Examples)
for a list of public-key cryptographic systems, most of which can be
used for a single signer use case.

### Schnorr signatures
The [basic case](https://en.wikipedia.org/wiki/Schnorr_signature) is a one-signer method, where the signer has a known public key and anyone can thus verify a signed message. The main advantage is simplicity (implementation, runtime, and size).


## 1 of N signatures
This is where one person signs, with the authority of a group of N
people.

### [Ring signatures](https://en.wikipedia.org/wiki/Ring_signature)

### [Group signatures](https://en.wikipedia.org/wiki/Group_signature)
* Anonymous unless/until the revocation manager revokes anonymity
* Impossible to tell whether two different signed messages were signed by the same signature
* Implementations:
  * [Ballare, Micciancio, Warinschi, 2003](http://cseweb.ucsd.edu/~daniele/papers/BMW.html)
  * [Boneh, Boyen, Shacham, 2004](https://crypto.stanford.edu/~dabo/papers/groupsigs.pdf)
  * [Practical Group Signatures without Random Oracles](https://eprint.iacr.org/2005/385)
  * [Direct Anonymous Attestation](https://www.zurich.ibm.com/security/daa/)

## M of N signatures
This is where at least M people must sign to bear the authority of the
group of N people. This is the obvious generalization of `1 of N`
schemes.


## Further reading and other links
* [Group Signature Schemes and Payment Systems Based on the Discrete Logarithm Problem](ftp://ftp.inf.ethz.ch/pub/crypto/publications/Cameni98.pdf) (Schnorr signatures and many others)
* [signature-json](https://github.com/refola/signature-json) where I'm trying to make signature choice determination scriptable...
