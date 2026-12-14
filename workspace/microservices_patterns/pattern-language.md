---
title: Pattern language
order: 4
---

<note type="info">
  A <highlight color="blue">**pattern**</highlight> is a reusable solution to a problem that occurs in a particular context

  *in a particular context* = works in some situations and doesn’t work in other situations. Example: if you have a small app with few users no need to scale it to the level of Netflix
</note>

<note type="info">
  A <highlight color="blue">**pattern language**</highlight> is a collection of related patterns

  Example: the Microservice architecture pattern language is a a collection of patterns that help you architect an application using the microservice architecture
</note>

Pattern description includes 3 sections: Forces, Resulting context, Related patterns

## Forces

<note type="info">
  <highlight color="blue">**Forces**</highlight> -- a section that describes issues you must address when solving a problem

  Example: Code must be easy to understand and have good performance
</note>

## Resulting context

<note type="info">
  <highlight color="blue">**Resulting context**</highlight> -- a section that describes consequences of applying a pattern
</note>

It consists of 3 parts:

- **Benefits** -- benefits of the pattern; includes resolved forces
- **Drawbacks** -- drawbacks of the pattern; includes unresolved forces
- **Issues** -- new problems that the pattern causes

## Related patterns

<note type="info">
  <highlight color="blue">**Related patterns**</highlight> -- a section that describes relationships between the pattern and other patterns
</note>

Kinds of relationships:

- <highlight color="yellow">**Predecessor**</highlight> -- a pattern that motivates the need for this pattern. \
  Example: the Microservice architecture pattern is the predecessor to the rest of the patterns in the pattern language, except the monolithic architecture pattern
- <highlight color="yellow">**Successor **</highlight>-- a pattern solving an issue caused by this pattern.\
  Example: service discovery patterns, the Circuit breaker pattern are successors to the Microservice architecture pattern
- <highlight color="yellow">**Alternative**</highlight> -- a pattern that provides an alternative solution to this pattern\
  Example: the Monolithic architecture pattern is an alternative to the Microservice architecture pattern and vice versa
- <highlight color="yellow">**Generalization**</highlight> -- a pattern that is a general solution to a problem\
  Example: there are different ways to implement the Single service per host pattern
- <highlight color="yellow">**Specialization**</highlight> -- a specialized form of a particular pattern\
  Example: Deploy a service as a container pattern is a specialization of Single service per host

![](./pattern-language.jpg "Visual representation of relationships between patterns"){width=1617px height=880px}
