# Initial Design
The initial concept (i.e. legacy SETools) was to create a set of independent/standalone utilities to handle typical Systems Engineering (SE) tasks, such as working group and technical review preparation and execution.

During development of the tools Gradle was explored as a solution for dependency management and software development automation.  After researching Gradle the determination was made to explore using Gradle as a more comprehensive framework for task and data integration, beyond the original set of standalone utilities.

# Gradle SE Framework Development
The approach used for development is to implement specific use cases.  This adds some amount of re-work when incorporating new use cases that affect multiple existing features, but it helps focus and push development forward.

## Meetings Plugin
The first use case for development is the implementation of a Gradle Domain Specific Language (DSL) for describing and automating typical meeting, or Working Group (WG), events.

### Meetings and Working Groups Use Case
#### Lifecycle
##### Draft Meeting Agenda

##### Draft Meeting Minutes

##### Draft Meeting Slides

##### Assemble Meeting Presentation

##### Publish Meeting Presentation

##### Publish Meeting Minutes

#### Features

#### Examples

## Risk Management Plugin
As an extension and an example of the benefits for modeling meetings, a plugin for automating Risk Management and Risk Reviews was developed from the previous Meetings Plugin work.

### Risk Management and Risk Review Use Cases
#### Lifecycle

#### Features
##### UML/SysML APIs and Plugins
The original toolset used the Eclipse UML2 and Papyrus SysML APIs to perform modeling.  The decision to use the Eclipse APIs was made to use a widely available Open Source API available for Java.  Both Eclipse UML2 and Papyrus SysML are widely used and supported.  As an added bonus, they are already available into the development tool currently in use (i.e. same modeling and programming tool).

#### Examples
[Basic Meetings Example](https://github.com/mfisch2011/setools/wiki/Basic-Meetings-Example)

