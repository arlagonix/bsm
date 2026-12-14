---
title: "Beyond microservices: Process and organization"
order: 6
---

**In addition to microservice architecture you need DevOps with continuous delivery/deployment and small, autonomous teams**

![](./beyond-microservices-process-and-organization.jpg){width=1452px height=842px}

## Software development and delivery organization

<note type="tip">
  If a team is too large, it is inefficient
</note>

<highlight color="yellow">**Divide a large single team into small teams**</highlight>\
Characteristics of such a team:

- *No more than 8-12 people*
- *Has a clearly defined business-oriented mission*. It develops and operates services that implement a feature or a business capability
- *Cross-functional*. It can develop, test and deploy its services on its own. There is no need to frequently communicate or coordinate with other teams

<highlight color="yellow">**Your application’s architecture mirrors the structure of the organization that developed it.**</highlight>\
So you need to design your organization so that its structure mirrors your microservice architecture

<highlight color="yellow">**The described development organization is much more scalable**</highlight>\
If you need to grow the organization, you add teams. If a team is too large, split it and its services.

## Software development and delivery process

<note type="tip">
  When using the microservice architecture, adopt agile development and deployment practices. Practice continuous delivery/deployment. Rely on automated tests

  For example, Scrum or Kanban
</note>

<note type="info">
  <highlight color="blue">**Continuous Delivery**</highlight> is the ability to get changes of all types--including new features, configuration changes, bug fixes and experiments--into production, or into the hands of users, safely and quickly in a sustainable way
</note>

The goal of continuous delivery/deployment (and, more generally, DevOps) is to <highlight color="yellow">**rapidly yet reliably deliver software**</highlight>

Metrics for assessing software development:

- **Deployment frequency**. How often software is deployed into production
- **Lead time.** Time from a developer checking in a change to that change being deployed
- **Mean time to recover.** Time to recover from a production problem
- **Change failure rate**. Percentage of changes that result in a production problem

## The human side of adopting microservices

<highlight color="yellow">**Take into account emotions that people experience during a transition to the microservices architecture**</highlight>\
You adopt the microservice architecture. It changes the architecture, organization, development process. It changes the working environment of people. People have emotions, don’t disregard them.

Three stages of how people respond emotionally to a change:

1. <highlight color="purple">**The period of emotional upheaval and resistance**</highlight>\
   People face a change and have to leave their comfort zone
2. <highlight color="purple">**The intermediate stage between the old and new ways of doing things**</highlight>\
   People are often confused and struggle to learn the new ways of doing things
3. <highlight color="purple">**The final stage**</highlight>\
   People enthusiastically embrace the new way of doing things and are starting to experience the benefits
