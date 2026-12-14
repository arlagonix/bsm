---
title: Microservice architecture benefits and drawbacks
order: 3
---

<note type="info">
  <highlight color="blue">**Microservice architecture**</highlight> is an architectural style that functionally decomposes an application into a set of microservices
</note>

## Benefits 👍

<highlight color="yellow">**Enables the continuous delivery and deployment of large, complex applications**</highlight>

- *Services are small*, thus it's easier to write automated tests, they execute faster.
- *You can deploy each service independently of others*, it helps to deploy changes frequently into production.

<highlight color="yellow">**Services are small and easily maintained**</highlight>

- *The code is easier for a developer to understand*. The small code base doesn't slow down the IDE.
- *Each service usually starts a lot faster than a large monolith does*. That makes developers more productive

<highlight color="yellow">**Services are independently deployed**</highlight>\
Each service can be deployed on hardware that's best suited to its resource requirements.

<highlight color="yellow">**Services are independently scaled**</highlight>

<highlight color="yellow">**Enables teams to be autonomous**</highlight>\
Each team is solely responsible for the development and deployment of one or more related services.

<highlight color="yellow">**Allows easy experimenting and adoption of new technologies**</highlight>\
When developing a new service, the developers are free to pick whatever language and frameworks are best suited for that service. Also you can rewrite existing services using better languages and technologies.

<highlight color="yellow">**Better fault isolation**</highlight>\
A memory leak in one service only affects that service. Microservices reduces risks of one misbehaving component bringing down the entire system.

## Drawbacks 👎

<highlight color="yellow">**Finding the right set of services is challenging**</highlight>

- *There is no concrete, well-defined algorithm how to decompose a system into services*. It's something of an art.
- *If you decompose a system incorrectly, you'll create a distributed monolith*. It has the drawbacks of both the monolithic architecture and the microservice architecture.

<highlight color="yellow">**Distributed systems are complex**</highlight>

- *Require a communication mechanism*. Services must communicate with one another via some mechanism.
- *Must deal with failures*. A service must be designed to handle partial failure and deal with the remote service either being unavailable or exhibiting high latency.
- *Challenging to write tests*. Writing automated tests that involve multiple services is challenging.
- *That makes development, testing, and deployment difficult*

<highlight color="yellow">**Deploying features that span multiple services requires careful coordination**</highlight>\
You have to create a rollout plan that orders service deployments based on the dependencies between services

<highlight color="yellow">**Deciding when to adopt the microservice architecture is difficult**</highlight>\
At the beginning of the development you don't face the problems that this architecture solves. Using microservice architecture might slow down development. That can be a major dilemma for companies that want to rapidly evolve the business model and their application.

## Conclusion

- <highlight color="yellow">**Be careful**</highlight>**.** The microservice architecture offer many benefits, but also has some significant drawbacks. Thus, don't undertake lightly adopting a microservice architecture.
- <highlight color="yellow">**Useful for complex apps**</highlight>**.** But for complex applications, such as a consumer facing web application or SaaS application, it’s usually the right choice. E.g. eBay, Amazon, Groupon, Gilt have all evolved from a monolithic architecture to a microservice architecture.
