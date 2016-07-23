Welcome to the multiverse wiki!

### Introduction

[**multiverse**](http://multi-verse.io) is a next generation data back-end to the widely used _Alembic_ file format.

> A poster about the multiverse technology has been accepted and published at SIGGRAPH Asia 2015, Kobe.

multiverse back-end relies on `Git`, a powerful distributed source control system. We inherit all the features introduced by Git, including:

- compact history and branching
- natural data de-duplication
- cryptographic data integrity
- SSH internet sharing protocol
- collaborative work capabilities

multiverse scene data representation allows for punctual access to individual scene elements, opening the door to multi-threaded I/O as well as easy scene updates.

To our knowledge, it is the first time that such a set of features is available to the production community.

![multiverse architecture diagram](http://multi-verse.io/images/multiverse-arch.png)

Now with its version 2.0.0 multiverse also takes advantage of `milliways`, a soon to be published powerful and fast on-disk key-value store C++ library.

### Documentation

- [API Extensions](multiverse-API)
- [Virtual Development Environment](https://github.com/j-cube/multiverse-build-machine) (powered by Vagrant)