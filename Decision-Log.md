# Technology on frontend
We consider using the following technologies in the frontend application:
- React
- Angular
- RiotJS

We decided to use React, because it is a state-of-the-art technology for a web frontend with a wide community supporting it. It is additionally already approved in big projects like Facebook. Finally, React is similar to RiotJS, which we learned in WEB3. We believe it should be easy to transfer our knowledge to React so that we do not have to start from scratch.

# Technology on frontend

* Status: [ accepted ] <!-- optional -->
* Deciders: [ Tram Anh Duong, Vanessa Haas, Markus Wüest, Martin Wädensweiler, Aleskandar Spasojevic, David Kern ] <!-- optional -->
* Date: [ 2019-03-06 ] <!-- optional -->

## Context and Problem Statement

For our product LaMaS we need a frontend application and need to decided which technology we should use.

## Considered Options

* [ React ]
* [ Angular ]
* [ RiotJS ]

## Decision Outcome

Chosen option: "[ RiotJS ]", because it is a state-of-the-art technology for a web frontend with a wide community supporting it. It is additionally already approved in big projects like Facebook. Finally, React is similar to RiotJS, which we learned in WEB3. We believe it should be easy to transfer our knowledge to React so that we do not have to start from scratch.

# Technology on backend 
About the backend application, we discussed many opportunities. One was, to use a Tomcat Server with Java Server Pages, another was to use the Java Spring Framework, and finally Google’s Firebase framework.

We didn’t get happy with the idea of a Tomcat Server that serves Java Server Pages, as this technology is no more a state-of-the-art and we could get into trouble with scalability of the server. At the end, we would need a lot time for the configuration of Tomcat and would always risk not to get what we need.

Spring Framework and Spring Boot was also in consideration. It has the advantage of being a Java Framework and all team members have previous knowledge in Java programming. However, a lot of effort to integrate authentication and handle video streaming features would be necessary to make the application work reliably. Therefore this option was deemed unsatisfying.

In conclusion, we decided to use Google’s Firebase framework. This framework has many advantages. Firstly, it’s easy to integrate with our frontend library, React. Additionally it has a lot of nice out-of-the-box features, for example the authentication system that we can use. It’s better to use an established system for authentication rather than trying to build one on our own (which would finally be in fact insecure). This will help us to focus on our main features without the need to worry about scalability, configurations or security on the server side. 