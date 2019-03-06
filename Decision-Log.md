# Technology on frontend
We consider using the following technologies in the frontend application:
- React
- Angular
- RiotJS

We decided to use React, because it is a state-of-the-art technology for a web frontend with a wide community supporting it. It is additionally already approved in big projects like Facebook. Finally, React is similar to RiotJS, which we learned in WEB3. We believe it should be easy to transfer our knowledge to React so that we do not have to start from scratch.

# Technology on backend 
About the backend application, we discussed many opportunities. One was, to use a Tomcat Server with Java Server Pages, another was to use the Java Spring Framework, and finally Google’s Firebase framework.

We didn’t get happy with the idea of a Tomcat Server that serves Java Server Pages, as this technology is no more a state-of-the-art and we could get into trouble with scalability of the server. At the end, we would need a lot time for the configuration of Tomcat and would always risk not to get what we need.

Spring Framework and Spring Boot was also in consideration. It has the advantage of being a Java Framework and all team members have previous knowledge in Java programming. However, a lot of effort to integrate authentication and handle video streaming features would be necessary to make the application work reliably. Therefore this option was deemed unsatisfying.

In conclusion, we decided to use Google’s Firebase framework. This framework has many advantages. Firstly, it’s easy to integrate with our frontend library, React. Additionally it has a lot of nice out-of-the-box features, for example the authentication system that we can use. It’s better to use an established system for authentication rather than trying to build one on our own (which would finally be in fact insecure). This will help us to focus on our main features without the need to worry about scalability, configurations or security on the server side. 


# [short title of solved problem and solution]

* Status: [proposed | rejected | accepted | deprecated | … | superseded by [ADR-0005](0005-example.md)] <!-- optional -->
* Deciders: [list everyone involved in the decision] <!-- optional -->
* Date: [YYYY-MM-DD when the decision was last updated] <!-- optional -->

Technical Story: [description | ticket/issue URL] <!-- optional -->

## Context and Problem Statement

[Describe the context and problem statement, e.g., in free form using two to three sentences. You may want to articulate the problem in form of a question.]

## Decision Drivers <!-- optional -->

* [driver 1, e.g., a force, facing concern, …]
* [driver 2, e.g., a force, facing concern, …]
* … <!-- numbers of drivers can vary -->

## Considered Options

* [option 1]
* [option 2]
* [option 3]
* … <!-- numbers of options can vary -->

## Decision Outcome

Chosen option: "[option 1]", because [justification. e.g., only option, which meets k.o. criterion decision driver | which resolves force force | … | comes out best (see below)].

### Positive Consequences <!-- optional -->

* [e.g., improvement of quality attribute satisfaction, follow-up decisions required, …]
* …

### Negative Consequences <!-- optional -->

* [e.g., compromising quality attribute, follow-up decisions required, …]
* …

## Pros and Cons of the Options <!-- optional -->

### [option 1]

[example | description | pointer to more information | …] <!-- optional -->

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

### [option 2]

[example | description | pointer to more information | …] <!-- optional -->

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

### [option 3]

[example | description | pointer to more information | …] <!-- optional -->

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* … <!-- numbers of pros and cons can vary -->

## Links <!-- optional -->

* [Link type] [Link to ADR] <!-- example: Refined by [ADR-0005](0005-example.md) -->
* … <!-- numbers of links can vary -->