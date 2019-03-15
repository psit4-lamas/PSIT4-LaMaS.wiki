* **Status:** accepted <!-- optional -->
* **Deciders:** Tram Anh Duong, Vanessa Haas, Markus Wüest, Martin Wädensweiler, Aleksandar Spasoale, David Kern <!-- optional -->
* **Date:** 2019-03-11 <!-- optional -->

## Context and Problem Statement

The team asked themself two questions?
* _How can we automate our deployment process?_
* _What form of automatic deployment process do we use?_

## Considered Options

* Continuous Delivery
* Continuous Deployment

## Decision Outcome

Chosen option: "Continuous Delivery", because comes out best (see below).

## Pros and Cons of the Options <!-- optional -->

### Continuous Delivery

* Good, because all team members can work on the developer branch.
* Good, because we could still control when we want to deploy to production.
* Bad, because we need two branches: "Develop" and "Production".

### Continuous Deployment

* Good, because it would automatically deploy to production.
* Bad, because the test coverage must be nearly 100%.
* Bad, because we would need to use feature toggles to turn off incomplete features.
* Bad, because we could face system outages during deployment.