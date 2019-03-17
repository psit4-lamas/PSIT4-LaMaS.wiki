* **Status:** accepted <!-- optional -->
* **Deciders:** Tram Anh Duong, Vanessa Haas, Markus Wüest, Martin Wädensweiler, Aleksandar Spasoale, David Kern <!-- optional -->
* **Date:** 2019-03-15 <!-- optional -->

## Context and Problem Statement

[Describe the context and problem statement, e.g., in free form using two to three sentences. You may want to articulate the problem in form of a question.]
_How can be automate our testing?_

## Decision Drivers <!-- optional -->

* should be easy to setup
* should be state of the art
* should be integrate-able into GitHub

## Considered Options

* Circle CI
* Travis CI

## Decision Outcome

Chosen option: "Circle CI", because the other options didn't work out for the team.

## Pros and Cons of the Options <!-- optional -->

### Circle CI

https://circleci.com

* Good, because projects can be tested and deployed automatically.
* Good, because it was a good alternative for Travis CI.

### Travis CI

https://travis-ci.com

* Good, because projects can be tested and deployed automatically.
* Bad, because the project must be configured on the correct website to work with GitHub.