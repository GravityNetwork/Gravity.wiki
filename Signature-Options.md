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

## 1 of N signatures
This is where one person signs, with the authority of a group of N
people.

## M of N signatures
This is where at least M people must sign to bear the authority of the
group of N people. This is the obvious generalization of `1 of N`
schemes.
