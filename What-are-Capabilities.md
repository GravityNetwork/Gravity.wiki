<div id="table-of-contents">
<h2>Table of Contents</h2>
<div id="text-table-of-contents">
<ul>
<li><a href="#org185f858">1. Habitat Chronicles: What Are Capabilities?</a>
<ul>
<li><a href="#orgd66f996">1.1. Intro</a></li>
<li><a href="#orgcba3fe3">1.2. Three ways to obtain a capabilitiy in an ocap system:</a></li>
<li><a href="#org0db73d4">1.3. Capability Patterns</a>
<ul>
<li><a href="#org2df2e8d">1.3.1. Modulation</a></li>
<li><a href="#org9ece9d7">1.3.2. Attenuation</a></li>
<li><a href="#orgfabba39">1.3.3. Abstraction</a></li>
<li><a href="#org2065c86">1.3.4. Combination</a></li>
</ul>
</li>
<li><a href="#orgdd373f6">1.4. Key areas where capabilities can have impact</a>
<ul>
<li><a href="#org75be721">1.4.1. Embedded systems</a></li>
<li><a href="#org8bebd77">1.4.2. Compartmentalized computation</a></li>
<li><a href="#orgc68e069">1.4.3. Distributed services</a></li>
<li><a href="#orga904902">1.4.4. Software engineering practices</a></li>
</ul>
</li>
<li><a href="#orgb1cde6b">1.5. Links</a></li>
</ul>
</li>
</ul>
</div>
</div>

<a id="org185f858"></a>

# [Habitat Chronicles: What Are Capabilities?](http://habitatchronicles.com/2017/05/what-are-capabilities/)

These are notes I took from Chip Morningstar's excellent comprehensive introduction to the capabilities discipline. The original notes can be found at [this repository](https://github.com/hierophantos/capable)

<a id="orgd66f996"></a>

## Introduction

-   in the object capability (ocap) model, a resource is an object and a **capability is an object reference**.
-   The access that a given capability enables is the method interface that the object reference exposes.
-   A capability is single thing that both designates a resource and authorizes some kind of access to it.
-   Norm Hardy’s motto: “don’t separate designation from authority”
    -   By designation, we mean indicating specifically which resource we’re talking about.
    -   And by authorizing we mean that we are allowing the access to happen.
-   **capabilities are transferable**
    "An important implication that falls out of this is that capabilities fundamentally enable delegation of authority. If you are able to do something, it means you possess a capability for that something. If you pass this capability to somebody else, then they are now also able do whatever it is. Delegation is one of the main things that make capabilities powerful and useful."
-   **object capabilities require strong encapsulation** so that one object can hold onto references to other objects in a way that these can’t be accessed from outside it
-   **capabilities must be unforgeable**
    "you can’t by yourself create a capability to a resource that you don’t already have access to"
-   in an object capabilitiy (ocap) system, a reference to an object is a capability.
    -   objects both wield capabilities and are resources themselves
-   **Principle of Least Authority (POLA)**:


<a id="orgcba3fe3"></a>

## Three ways to obtain a capabilitiy in an ocap system:

1.  **Creation**
    -   We follow the convention that, as a byproduct of the act of creation, the creator receives a capability that provides full access to the new resource.
2.  **Transfer**
    -   Capability passing is how the authority graph – the map of who has what authority to do what with what – can change over time
    -   the lack of a principled way to talk about how authorities change over time is another big problem with the ACL model
3.  **Endowment**
    -   Endowment means you were born with the capability. An object’s creator can give it a reference to some other object as part of its initial state.
    -   creation + transfer
    -   can use to have an immutable object that holds a capability
    -   avoid infinite regress

In OCaps, the vast majority of access control decisions are realized by the logic of how the resources themselves operate. Most access control choices are subsumed by the code of the corresponding objects. At the granularity of individual objects, the decisions to be made are usually simple and clear from context, further reducing the cognitive burden. Only at the periphery, where the system comes into actual contact with its human users, do questions of policy and human intent arise. And in many of these cases, intent can be inferred from the normal acts of control and designation that users make through their normal UI interactions (such as picking a file from a dialog or clicking on a save button, to return to the example we began with).

Consequently, thinking about access control policy and administration is an entirely different activity in an ocap system than in an ACL system. This thinking extends into the fundamental architecture of applications themselves, as well as that of things like programming languages, application frameworks, network protocols, and operating systems.


<a id="org0db73d4"></a>

## Capability Patterns


<a id="org2df2e8d"></a>

### Modulation

-   One object modulates access to another object
-   Example: **revoker**
    Instead of giving my reference (capability), I give an intermediate object that holds my capability but remains controlled by me. Example: a message forwarder that can later drop its forwarding pointer.
    -   The revoker pattern can be extended to enable delegation to be auditable
-   Can switch on or off, can depend on time, date, location, etc.
-   Can put control on the frequency or quantity used
-   Example: Use-once capability with a built-in expiration date
-   Example: An intermediate object that requires payment in exchange for access, etc
-   capabilities are essentially bearer instruments &#x2013; they convey their authority to whoever holds them, without regard to who the holder is


<a id="org9ece9d7"></a>

### Attenuation

-   reducing a capability's scope of authority
-   Example: An OCap may have access to a computer's file system. Using attenuation, we can return an intermediary capability of just a particular file or subdirectory.
-   Read-only access
-   useful for packaging access to existing, non-capablity oriented world into capabilities
-   mediate access to network communications
    -   limit connections to particular domains
    -   allow applications to be securely distributed across datacenters without enabling them to talk to arbitrary hosts on the internet &#x2013; the sort of thing that would normally be regulated by firewall configuration, but without the operational overhead or administrative inconvenience


<a id="orgfabba39"></a>

### Abstraction

-   Packing lower level capabilities into more convenient APIs
-   example: package read-only file cap into an input steram object
-   example: Unix \`passwd\` command is an example of abstracting lower level details of file access and data formats


<a id="org2065c86"></a>

### Combination

-   Uses two or more capabilities together to create a new capability to some specific joint functionality, or create something truly new
-   Example: In a Cap OS for mobile smartphones, having a combined capability composed of the *authority* to capture images with camera, the *authority* to obtain position with GPS, the *authority* to read system clock.


<a id="orgdd373f6"></a>

## Key areas where capabilities can have impact


<a id="org75be721"></a>

### Embedded systems

Capabilities are a good way to organize an OS.

-   [KeyKOS](http://cap-lore.com/CapTheory/upenn/)
    Developed in 1980s for IBM mainframes. Code for KeyKos is open source. Has inspired:
    -   [The EROS Operating System](https://web.archive.org/web/20031029002231/http://www.eros-os.org:80/)
    -   [The CapROS Operating System](http://www.capros.org/)
    -   [Coyotes OS](http://www.coyotos.org/)
-   [seL4](https://sel4.systems/) is a secure variant of the L4 operating system. Also open source.
-   often don't need to depend on legacy systems and can be more stand alone, and so these operating systems can be an opportunity for embedded devices
-   recent security incidents around compromised IoT devices highlight the vulnerability of application code that have unfettered access to the underlying hardware. This massive violation of least privilege then makes these devices highly vulnerable to exploitation when an attacker finds flaws in the application code.
-   Rigorously compartmentalizing available functionality would greatly reduce the chances of these kinds of vulnerabilities
-   Developers would like to build more secure systems. "One way to tilt the balance in our favor would be to give them a platform that more or less automatically delivers desirable security and reliability properties as a consequence of developers simply following the path of least resistance. This is the payoff that building on top of a capability OS offers."


<a id="org8bebd77"></a>

### Compartmentalized computation

-   **Safety-through-compartmentalization**: isolate independent pieces of computation so they can’t interfere with each other
-   even if an individual VM is compromised due to an exploitable flaw in the particular mix of application code, libraries, and OS services that it happens to be running, this does not gain the attacker access to other, adjacent VMs running on the same hardware
-   What virtualization brings to the table is to give application and service operators control over a raft of version and configuration management issues that were traditionally out of their hands
-   **Virtualization doesn’t just free us from fights over which version of Linux to use, but which operating system entirely**
-   Can run [Linux on seL4](https://wiki.sel4.systems/FrequentlyAskedQuestions#Can_I_run_Linux_on_top_of_seL4.3F)
-   [Frozen Realms](https://github.com/tc39/proposal-frozen-realms) - capability-based containment module on the road to ecmascript standardization


<a id="orgc68e069"></a>

### Distributed services

**the service chaining problem**:
One service requests another service, perhaps requesting yet another service. Whose authority is used/needed? If you give credentials to one, it can exercise any authority you can on your behalf, perhaps maliciously or in undesired or unintended ways and can be a source of exploitation. 

-   Examples of implementing ocaps in existing infrastructure
    -   Alan Karp's [Zebra Copy: A Reference Implementation of Federated Access Management](http://www.hpl.hp.com/techreports/2007/HPL-2007-105.html): Federated Identity Management for services that cross enterprise boundaries
    -   [Security Assertion Markup Language - Wikipedia](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language)
    -   [RFC 6750 - The OAuth 2.0 Authorization Framework: Bearer Token Usage](https://tools.ietf.org/html/rfc6750)


<a id="orga904902"></a>

### Software engineering practices

Capabilities as applied in software application, such as language usage/design.

-   "code produced with [object capabilities tools] and techniques had greater odds of being correct on the first try compared to historical experience"
-   "The key insight is that measures that prevent deliberate misbehavior tend to be good at preventing accidental misbehavior also"
-   [E programming language](http://www.erights.org/)
-   [Joe-E - Wikipedia](https://en.wikipedia.org/wiki/Joe-E) - a pure ocap subset of Java
-   **taming**:  pruning the standards library of unsafe code
-   Rules for taming Java:
    1.  All instance variables must be private
    2.  No mutable static state or statically accessible authority
        -   static variables must be declared \`final\`
        -   may only reference objects that are themselves transitively immutable
        -   constructors and static methods must not provide access to any mutable state or side-effects
    3.  No mutable state accessible across thread boundaries
    4.  These rules simply ensure the qualities of reference unforgeability and encapsulation


<a id="orgb1cde6b"></a>

## Links

-   [Capability Theory by Sound Bytes](http://www.cap-lore.com/CapTheory/)
-   [Zebra Copy: A Reference Implementation of Federated Access Management](http://www.hpl.hp.com/techreports/2007/HPL-2007-105.html)
-   [Programming Semantics for Multiprogrammed Computations](https://www.princeton.edu/~rblee/ELE572Papers/Fall04Readings/ProgramSemantics_DennisvanHorn.pdf)
-   [Category:Walnut — ERights.org Wiki](http://wiki.erights.org/wiki/Walnut)
-   [Distributed Electronic Rights in JavaScript](https://research.google.com/pubs/pub40673.html)
-   [Tahoe - The Least-Authority Filesystem](http://eprint.iacr.org/2012/524.pdf)

