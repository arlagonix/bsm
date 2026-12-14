---
title: Microservice architecture pattern language
order: 5
---

<note type="info">
  <highlight color="blue">**The Microservice architecture pattern language**</highlight> is a collection of patterns that help you architect an application using the microservice architecture
</note>

The pattern language helps to understand if it’s worth to use microservices architecture. If it’s worth, then it helps to solve issues that happen when you implemente this architecture

![](./microservice-architecture-pattern-language-hd.jpg){width=1251px height=746px}

3 layers of patterns:

- <highlight color="yellow">**Infrastructure patterns**</highlight> -- patterns solving infrastructure issues outside of development
- <highlight color="yellow">**Application infrastructure patterns**</highlight> -- patterns solving infrastructure issues that also impact development
- <highlight color="yellow">**Application patterns**</highlight> -- patterns solving problems that developers face

## Patterns for decomposing an app into services

![](./microservice-architecture-pattern-language-3.jpg){width=490px height=215px}

- <highlight color="yellow">**Decompose by business capability**</highlight> -- a pattern that organizes services around business capabilities
- <highlight color="yellow">**Decompose by subdomain**</highlight> -- a pattern that organizes services around domain driven design (DDD) subdomains

## Communication patterns

![](./microservice-architecture-pattern-language.jpg){width=843px height=701px}

When you use microservice architecture you get a distributed system. Those microservices need to communicate with one another and external services. IPC stands for interprocess communication

5 groups of communication patterns:

- <highlight color="yellow">**Communication style**</highlight> -- what communication mechanism to use?
- <highlight color="yellow">**Discovery**</highlight> -- how does a client of a service determine the IP address of a service instance so that, for example, it makes an HTTP request?
- <highlight color="yellow">**Reliability**</highlight> -- how to ensure that communication between services is reliable even though services can be unavailable?
- <highlight color="yellow">**Transactional messaging**</highlight> -- How to integrate sending of messages and publishing of events with database transactions that update business data?
- <highlight color="yellow">**External API**</highlight> -- How do clients of your application communicate with the services?

## Data consistency patterns for implementing transaction management

![](./microservice-architecture-pattern-language-saga.jpg){width=2048px height=593px}

We need to ensure loose coupling. To do this, each service must have its own database. That causes significant issues. The Saga pattern solves them

<note type="info">
  <highlight color="blue">**Saga pattern**</highlight> -- a pattern that helps to maintain data consistency
</note>

## Patterns for querying data in a microservice architecture

![](./microservice-architecture-pattern-language-2.jpg){width=1568px height=544px}

Services might need to return data owned by other services. A service’s data is only accessible via its API. So there are challenges in approaching that task

<note type="info">
  <highlight color="blue">**API composition pattern**</highlight> -- a pattern that invokes APIs of one or more services and aggregates results
</note>

<note type="info">
  <highlight color="blue">**Command query responsibility segregation (CQRS) pattern**</highlight> -- a pattern that maintains one or more easily queried replicas of the data
</note>

## Service deployment patterns

![](./microservice-architecture-pattern-language-deployment.jpg){width=1710px height=1080px}

When we have a monolithic application, there is a single application to deploy. You have to run multiple instances of the app behind a load balancer

When we have a microservices-based app it’s more complicated. There may be tens or hundreds of services written in different languages and frameworks. Quite a lot to manage

<note type="info">
  <highlight color="blue">**Multiple services per host**</highlight> -- a traditional pattern of deploying services using their language-specific packaging, such as WAR files
</note>

<note type="info">
  <highlight color="blue">**Single service per host**</highlight> -- a modern pattern that encapsulates a service’s technology stack
</note>

<note type="info">
  <highlight color="blue">**Service deployment platform**</highlight> -- a pattern that relies on an automated, self-service platform for deploying and managing services
</note>

<note type="info">
  <highlight color="blue">**Serverless deployment**</highlight> -- a modern pattern that relies on a serverless platform that runs your code so there is no need to worry about managing infrastructure
</note>

## Observability patterns provide insight into application behavior

When the app works we want to know its runtime behavior and troubleshoot problems like failed requests and high latency

When we have a monolithic app, the requests are handled in a simple, straightforward way. Each incoming request is load balanced to a particular app instance, which makes a few calls to the database the returns a response. When you want to understand how a request was handled, you open the log file of the app instance that handled the request

When we have a microservice app, a request can bounce around multiple services before a response is finally returned to a client. There is no a single log file to examine. Problems with latency are more difficult to diagnose because there are multiple services.

<note type="info">
  <highlight color="blue">**Health check API**</highlight> -- expose an endpoint that returns the health of the service
</note>

<note type="info">
  <highlight color="blue">**Log aggregation**</highlight> -- log service activity and write write logs into a centralized logging server, which provides searching and alerting
</note>

<note type="info">
  <highlight color="blue">**Distributed tracing**</highlight> -- assign each external request a unique ID and trace requests as they flow between services
</note>

<note type="info">
  <highlight color="blue">**Exception tracking**</highlight> -- report exceptions to an exception tracking service, which deduplicates exceptions, alerts developers, and tracks the resolution of each exception
</note>

<note type="info">
  <highlight color="blue">**Application metrics**</highlight> -- Maintain metrics, such as counters and gauges, and expose them to a metrics server
</note>

<note type="info">
  <highlight color="blue">**Audit logging**</highlight> -- log user actions
</note>

## Patterns for the automated testing of services

When we have a microservice app, it’s easier to test individual services. They’re much smaller than a monolithic app. Though, we must test that different services work together and avoid complex, slow, and brittle end-to-end test that test multiple services together.

Patterns that test services in isolation:

<note type="info">
  <highlight color="blue">**Consumer-driven contract test**</highlight> -- verify that a service meets the expectations of its clients
</note>

<note type="info">
  <highlight color="blue">**Consumer-side contract test**</highlight>--Verify that the client of a service can communicate with the service
</note>

<note type="info">
  <highlight color="blue">**Service component test**</highlight> -- test a service in isolation
</note>

## Patterns for handling cross-cutting concerns

In a microservice architecture, there are numerous concerns that every service must implement. For example, the observability patterns and discovery patterns. When developing a new service, it would be too time consuming to reimplement these concerns from scratch

<note type="info">
  <highlight color="blue">**Externalized Configuration pattern**</highlight> -- a pattern that supplies configuration parameters such as database credentials to a service at runtime
</note>

<note type="info">
  <highlight color="blue">**Microservice Chassis pattern**</highlight> -- a pattern that builds services on top of a framework that handles these concerns
</note>

## Security patterns

In a microservice architecture, users are typically authenticated by the API gateway. It must then pass information about the user, such as identity and roles, to the services it invokes. The API gateway passes an access token, such as JWT (JSON Web Token), to the services, which can validate the token and obtain information about the user

<note type="info">
  <highlight color="blue">**Access token pattern**</highlight>
</note>
