---
title: Microservices
order: 2
---

<note type="info">
  <highlight color="blue">**Microservice**</highlight> is a mini application that implements narrowly focused functionality.
</note>

## Features of microservices

- <highlight color="yellow">**Each service has its own focused set of responsibilities**</highlight>
- <highlight color="yellow">**The services are loosely coupled**</highlight>**.** They are independent so that changes in one service will not affect any other
- <highlight color="yellow">**Each service has its own database**</highlight>**.** This allows to achieve loose coupling. Also developers can change a service's schema without having to coordinate with developers working on other schemas.
- <highlight color="yellow">**The services communicate only via APIs**</highlight>
- <highlight color="yellow">**You can develop, test, deploy and scale each microservice independently**</highlight>

## Example of splitting into microservices

- **Order Service**. Manages orders
- **Delivery Service.** Manages delivery of orders from restaurants to consumers
- **Restaurant Service**. Maintains information about restaurants
- **Kitchen Service.** Manages the preparation of orders
- **Accounting Service**. Handles billing and payments
