Date: 2024-12-10

Time: 10:30 - 11:30 CET

Zoom link: https://eclipse.zoom.us/j/88355846327?pwd=Ad2AXNDyi2t5v18L3lGTUALDqLJCFg.1

The Ankaios community meeting brings committers, contributors and users of Eclipse Ankaios together. All kinds of topics around Ankaios like ideas for new features or problems can be discussed.

## Participants

* Holger
* Gabriel
* Rares
* Ahmed
* Mahmoud
* Filipe
* Felix
* Haritha
* Manju
* Raviprasad
* Pawel

## Agenda / Minutes

1. Introduction of participants
2. New features as part of Ankaios v0.5.0
    * Python SDK
    * Separated config objects
    * Fleet management using Ankaios
    * Listing agents
    * Get node resource availability
    * Shell completion
3. Outlook of new features
4. Getting involved
5. Other topics
    * Persistency: Currently no persistency is required for Ankaios as the state is kept in memory. However there might be a use case to store the latest state before shutdown such that the same workloads can be started by Ankaios again.
    * Resource usage: Ankaios is able to list resource usage for every node. A possible enhancement might list resource usage per workload
    * A question was raised by Ahmed, if Ankaios could be integrated in Eclipse Leda. However, the last commit in the [leda repo](https://github.com/eclipse-leda/leda) is more than a year ago. Also an issue has been created [eclipse-leda/meta-leda#212](https://github.com/eclipse-leda/meta-leda/issues/212) to integrate Ankaios Yocto meta-layer in Leda which has not received an answer by a maintainer yet.
