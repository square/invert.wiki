# Use Cases for Invert
NOTE: These are not all planned features, but ideas on how Invert could be used, and the with these, the general vision.

Flow Diagram
1. Configure invert with a set of `Collector`s that are applicable to your project, as well as Ownership (by module). ->
1. Execute Gradle Plugin ->
1. Generate Invert Report
1. Publish Invert Report on GitHub Pages after each commit to `main` for an up to date source of project-relevant information.

## Features
* Provide the ability to query a fully configured, inverted dependency graph (who uses you, not who you use).
* Surface information about the Gradle configuration for the project, broken down by module.
* Surface static insights about your codebase via static analysis, by module.
* Provide advanced, dynamic report allowing exploration of data.

## Secondary Goals
* Integrate/play nicely with GitHub to provide metadata deep links.

## Invert Project Technical/Architectural Goals
* Support Deep Links for All Report Pages
* Support dynamic loading of data
* Provide a way for someone to extend the report to build their own.
* Lean into Kotlin's K2 FIR analysis over PSI to be able to support semantic insights on code

## Ownership
It's critical to know Ownership for each module to be able to surface insights by owner.

## Collectors

This is a pluggable way to provide a set of `Collector`s to gather data and metrics in your projects.  There should be some off-the-shelf standard ones, and it should be easy for you to add your own.

### Collector - Imports and Usages
* Determine where a certain class or import is being referenced.  This is could be helpful for auditing or migrations to help surface usages and group them by owner.

### Collector - Dependency Injection Provides & Injects
* Type specific `@Provides` and `@Binds` where items are bound to the [Dagger](https://github.com/google/dagger) Dependency graph.
  * Additionally, this could be determined for [Anvil](https://github.com/square/anvil).
  * Or it could be done for other DI libraries.
* Type specific `@Inject` injection points for [Dagger](https://github.com/google/dagger) and [Anvil](https://github.com/square/anvil).

### Collector - `@Suppress` Annotations
* A count & list of reference to where the annotation is used, and grouped by type.
