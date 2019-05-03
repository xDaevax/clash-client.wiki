# Architecture

This section of the Wiki defines the overall vision for the project architecture, structure, and common conventions used.

## Vision

There are other Clash of Clans libraries and repositories out there all with their own set of design goals.  This library was designed based on a personal development philosophy that includes many modern and time-tested "best-practices" as well as pattern-based development ideas.

The following are the primary design goals of the library:

- Easy to Use
- Extensible
- Testable
- Powerful

While opinions differ on what these are, this wiki will provide additional detail and clarification surrounding the goals and design principles

## Projects
The clash-client library is comprised of two primary projects:

- ClashClient
- ClashClient.Common

The Common project contains cross-cutting or "boilerplate" code the primary ClashClient project uses to isolate dependencies and provide a layer of indirection that can be substituted or extended by your own code.

The ClashClient project contains the primary business logic and types needed to work with the Clash of Clans API.

In addition to the primary projects, 3 testing libraries are used for automated tests that you can exercise against the code-base.

- ClashClient.Tests
- ClashClient.Common.Tests
- ClashClient.TestHelpers

The ClashClient.Tests project contains unit and integration tests for the primary business logic, while the ClashClient.Common.Tests project contains fixtures and tests related to the boilerplate / dependency isolated library types and functions.  The TestHelpers library is used to simplify writing tests.

## Layers

In general, types in the library are divided in the following layers.

|Layer|Description|
|:--|:--|
|Provider|Handles cross-cutting concerns such as logging, caching, configuration, or contains logic that is otherwise unrelated to processing business logic|
|Model|POCO with little to no business logic used to represent stateful data or transactional data|
|Client|Connectivity layer used to consume external content or resources and tends to require connection management|

### Layer Usage
In general, layers have the following rules:

- POCO types have near zero external dependencies outside of other POCO references
- Providers are *generally* without other dependencies, though in some cases providers can have dependencies on other providers
- Clients have the highest degree of composition and can depend on multiple providers, though they should not depend on other clients.
- POCO constructors initialize all required fields to a meaningful default.
- POCO properties are implemented using the [Null Object Pattern](https://en.wikipedia.org/wiki/Null_object_pattern) to avoid extraneous null checks
- Providers, Clients, and other logic-oriented dependencies expose interfaces that should be used in favor of concrete types to promote loose coupling and extensibility