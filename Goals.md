## Goals

This project aims to compliment existing [Chaos Engineering](http://principlesofchaos.org) tools with a focus on injecting chaos into PaaS offerings. Our primary focus is on [Azure](https://azure.com) scenarios, but an explicit goal is to ensure we have a platform agnostic design. As such, cloud specific scenarios should never be included in core tooling or SDKs in such a way that their use is mandatory.

Further, this project __does not__ aim to be a replacement for IaaS chaos tools, such as:

* [Simian Army](https://github.com/Netflix/SimianArmy)
* [Chaos Monkey](https://github.com/netflix/chaosmonkey)