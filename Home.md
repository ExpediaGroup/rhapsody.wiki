Rhapsody is a Reactive Streams framework with support for at-least-once processing. Much of what Rhapsody is about is documented in the [README](../README.md).

## TL;DR

Rhapsody provides a framework around the usage of Reactive Streams with semantics for guaranteeing that all messages are processed at least once. Rhapsody is _not_ intended to be a replacement for any fluent Reactive Streams library. In addition, Rhapsody includes some opinionated integrations with other APIs and QoS functionalities that are outside the scope of strictly implementing the Reactive Streams API.