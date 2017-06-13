By way of background, I'm following the object capabilities rabit-hole all the way down.

## Object-Capability Model

* [What are capabilities](http://habitatchronicles.com/2017/05/what-are-capabilities/)
* [E in a walnut](http://www.skyhunter.com/marcs/ewalnut.html)
* ["The object reference graph becomes the access graph."](http://wiki.c2.com/?ObjectCapabilityModel)
* [Capability myths demolished 1](https://blog.acolyer.org/2016/02/16/capability-myths-demolished/)
* [Capability myths demolished 2](http://www.erights.org/elib/capability/duals/myths.html)
* [An Ode to the Granovetter diagram](http://www.erights.org/elib/capability/ode/index.html)
* [Capability Oriented Programming](http://wiki.c2.com/?CapabilityOrientedProgramming)

## ACID Stuff:

* [Write-Ahead Logging](https://en.wikipedia.org/wiki/Write-ahead_logging)
* [Shadow Paging](https://en.wikipedia.org/wiki/Shadow_paging)

## Security

* [Confused deputy problem](https://en.wikipedia.org/wiki/Confused_deputy_problem)
* [Capability security model](http://wiki.c2.com/?CapabilitySecurityModel)

## Basic Math and CS

* [Lambda calculus](https://en.wikipedia.org/wiki/Lambda_calculus)
* [Lambda Calculus - Computerphile](https://www.youtube.com/watch?v=eis11j_iGMs)
* [Modular arithmetic](https://en.wikipedia.org/wiki/Modular_arithmetic) (essential for many, many crypto schemes)
* More in-depth mathematics needed for crypto:
  * [Finite field](https://en.wikipedia.org/wiki/Finite_field) (Our focus: prime-order fields)
  * [The mathematical groups most often used for Schnorr signatures](https://en.wikipedia.org/wiki/Schnorr_group)
    * [Subgroups of cyclic groups](https://en.wikipedia.org/wiki/Subgroups_of_cyclic_groups) (Further background on why Schnorr groups are mathematically sound for the desired properties)

## Schnorr signatures, Zero-knowledge proofs, and Multisig
* [Terse description of a Schnorr signature's mathematics](https://en.wikipedia.org/wiki/Schnorr_signature)
  * [Schnorr's patent](https://www.google.com/patents/US4995082)
* Security considerations of Schnorr signatures (many parts apply to many other crypto schemes):
  * [Why it's so difficult to break Schnorr signatures (and many other crypto schemes)](https://en.wikipedia.org/wiki/Discrete_logarithm#Cryptography)
  * [Why we must use prime-order groups](https://en.wikipedia.org/wiki/Pohlig%E2%80%93Hellman_algorithm)
  * [Why we need the primes to be large and why reusing primes excessively is bad](https://en.wikipedia.org/wiki/Logjam_(computer_security))
  * Most-efficient publicly known ways to solve prime-order-group discrete logarithm problems: [Pollard's rho algorithm for logarithms](https://en.wikipedia.org/wiki/Pollard%27s_rho_algorithm_for_logarithms) and [Index calculus algorithm](https://en.wikipedia.org/wiki/Index_calculus_algorithm)
    * [Current records](https://en.wikipedia.org/wiki/Discrete_logarithm_records)
  * [Legality of export from the U.S.A.](https://en.wikipedia.org/wiki/Export_of_cryptography_from_the_United_States)
* Zero-knowledge proofs
  * [Non-interactive zero-knowledge proof](https://en.wikipedia.org/wiki/Non-interactive_zero-knowledge_proof) (a.k.a., zk-SNARK)
  * Zcash Blog: Explaining SNARKs Part: [I](https://z.cash/blog/snark-explain.html), [II](https://z.cash/blog/snark-explain2.html), [III](https://z.cash/blog/snark-explain3.html), [IV](https://z.cash/blog/snark-explain4.html), [V](https://z.cash/blog/snark-explain5.html), [VI](https://z.cash/blog/snark-explain6.html)
* Multisig: see [[Signature Options]]


## Capabilities V. ACL diagrams

Breach in an ACL oriented system:

[[https://raw.githubusercontent.com/wiki/GravityNetwork/Gravity/images/acl_example1.png|alt="ACL Breach Example 1"]]

Breach in a Capabilities Oriented system:

[[https://raw.githubusercontent.com/wiki/GravityNetwork/Gravity/images/capabilties_example1.png|alt="Capabilities Breach Example 1"]]
