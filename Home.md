Welcome to the Multiverse wiki!

### Introduction

[**Multiverse**](http://multi-verse.io) — Next generation data back-end to the widely used _Alembic_ file format.

> A poster about the multiverse technology has been accepted and published at SIGGRAPH Asia 2015, Kobe.

![Multiverse SIGGRAPH Poster PDF](http://multi-verse.io/images/multiversepdf.png)

[Multiverse PDF](http://multi-verse.io/pdfs/multiverse.pdf)

The `Multiverse` back-end relies on `Git`, a powerful distributed source control system. We inherit all the features introduced by Git, including:

- compact history and branching
- natural data de-duplication
- cryptographic data integrity
- SSH internet sharing protocol
- collaborative work capabilities

`Multiverse` scene data representation allows for punctual access to individual scene elements, opening the door to multi-threaded I/O as well as easy scene updates.

> To our knowledge, it is the first time that such a set of features is available to the production community.

![multiverse architecture diagram](http://multi-verse.io/images/multiverse-arch.png)

Now with its version 2.0.0 Multiverse also takes advantage of `Milliways`, a soon to be published powerful and fast on-disk key-value store C++ library.

### Documentation

- [API Extensions](multiverse-API)
- [Virtual Development Environment](https://github.com/j-cube/multiverse-build-machine) (powered by Vagrant)