Date: 2025‐07-21

Time: 15:00 - 16:00 CEST

Zoom link: https://eclipse.zoom.us/j/88525334800?pwd=rY2akn5zut0NNoki0WuvT5rpGoaO9Y.1

The Ankaios community meeting brings committers, contributors and users of Eclipse Ankaios together. All kinds of topics around Ankaios like ideas for new features or problems can be discussed.

## Participants

* Holger
* Kaloyan
* Christoph
* Oliver
* Gaby
* Rares
* Keno
* Badi

## Agenda

1. Introduction of participants
2. Status of upcoming v0.6 release
3. Roadmap
4. Getting involved
5. Others

## Minutes

Question: Does Ankaios support updating manifest files?<br/>
Answer: Yes. If a manifest file is changed and `ank apply <manifest>` is called again, Ankaios will update the resources.

Q: What communication channels does Ankaios support for external communications?<br/>
A: Ankaios supports IP communication to the outside world and any other communication scheme provided by Linux. If a device is available that can be mounted in the container and used by the workload (for V2X or similar).

Q: When performing a dry-run (see [#309](https://github.com/eclipse-ankaios/ankaios/issues/309)), will Ankaios check the available resources and complain when it does not fit?<br/>
A: No, Ankaios does not have information about the required resources of a new workload. This could be determined offline and provided as metadata (e.g as tags) to the manifest such that a special workload can check that information and perform required steps (operator pattern).


