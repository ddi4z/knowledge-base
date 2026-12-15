# Software Architecture

Software architecture is the set of structures needed to reason about a
system. These structures consist of software elements, relationships among
those elements, and the properties of both.

Software architecture is often described as addressing important decisions
early. However, this is not always the case in agile development.

## Structures

A structure is a set of elements and their relationships.

A structure is architectural if it supports reasoning about the system and
its properties.

The primary types of structures are:

- Component-and-connector structures
- Module structures
- Allocation structures

Components are the principal units of computation. They may include services,
peers, clients, servers, filters, or other types of runtime elements.
Connectors are the communication vehicles among components, such as
call-return operations, process synchronization mechanisms, or pipes.

Module structures partition a system into implementation units, called
modules in this context. Allocation structures map software structures to
the system's nonsoftware structures, such as its organization or its
development, testing, and execution environments.

An architecture is an abstraction that selects and hides certain elements.
Architecture is a subset of design: not every design decision is an
architectural decision.

Every system has an architecture because it has elements and relationships.

## System and Software Architecture

System architecture maps functionality to software and hardware and describes
interactions with people.

For example:

```text
Client
   |
Web Browser
   |
Web Server
   |
Application Server
   |
Database
```

System architecture determines which functions execute on particular
processors and communicate through different types of networks. Software
architecture describes how those functions are structured and how programs
communicate across processes.

- **System architecture:** Where does each component execute, and how do the
  machines connect?
- **Software architecture:** How is the software organized, and how do its
  modules communicate?

Software architecture also maps software to hardware, but it places greater
focus on quality attributes. System and software architects generally
exchange ideas and perspectives throughout these decisions.

## Enterprise Architecture

Enterprise architecture describes the structure and behavior of an
organization's processes, information flows, personnel, and organizational
subunits.

An enterprise architecture can define, for example, the data models used by
different systems to interact. It can also specify rules governing how the
enterprise's systems interact with external systems.

## Architectural Structure Types (module)

### Decomposition Structure

A decomposition structure supports modifiability by dividing each module into
submodules until each module is easy to understand. It commonly includes
documentation and tests.

### Uses Structure

The units in a uses structure are modules or classes.

One unit of software uses another if the correctness of the first requires
the presence of a correctly functioning version of the second, rather than a
stub. A uses structure also helps divide a large system into subsets that
have independent implementations.

### Layer Structure

Each layer acts as an abstract virtual machine that provides services through
an interface. Layers can use other layers. In a strict layered system, a
layer couples only to the adjacent layer, although systems more commonly
allow multiple connections. Layers generally communicate in one direction.

### Class Structure

The class structure uses **inherits-from** or **is-an-instance-of**
relationships. It supports reasoning about collections of similar behavior
or capabilities and about parameterized differences. A class diagram commonly
represents this view.

### Data Model

A data model is commonly represented as an entity-relationship diagram.

## Component-and-Connector Structures

In component-and-connector (C&C) structures, modules become executable
components. C&C structures are therefore distinct from module structures and
focus on dynamic behavior.

The relationship between components is called an attachment.

### Service Structure

A service structure is based on services that interoperate, for example through
messages.

### Concurrency Structure

In a concurrency structure, the units are components and their relationships
are communication methods. It helps identify opportunities for parallel
execution. Components are organized into logical threads, each representing
a sequence of computations.

## Allocation Structures

### Deployment Structure

The relationships in a deployment structure are "allocated to" and "migrates
to." This structure can reveal many quality attributes, especially
deployability. It describes how software elements execute on hardware
elements and communicate across them.

### Implementation Structure

An implementation structure maps modules to concrete implementations in the
different execution environments.

### Work Assignment Structure

A work assignment structure determines which team implements each component
and has architectural and management implications. It also defines how teams
communicate, such as through wikis or email.

In general, structures are related in many-to-many relationships; they are not
isolated.

Create a structure only when it provides clarity and helps demonstrate
satisfaction of quality attributes. In general, less is better.

There are no inherently good or bad architectures—only architectures that
fit their context better or worse.

## Recommendations

- An architecture should be designed by one person or a small group.
- It should be based on quality attributes.
- It should be based on views, which combine one or more structures.
- Quality attributes should be prioritized early in development, although they
  can be improved later.
- The architecture should use incremental implementation to test ideas and
  fail quickly. Skeletal implementations may be used.
- Modules should be well defined according to information hiding and
  separation of responsibilities. A component's internal information should
  be changeable without affecting other components, typically through
  abstractions.
- Patterns and tactics should be used whenever possible.
- A software architecture should not be tightly coupled to a specific tool
  version. If it is, the design should make tool changes easy.
- Modules that emit data should be separated from modules that produce data
  so the system can evolve incrementally.
- Modules and components are not always one-to-one, especially in concurrent
  systems.
- Each process should be written clearly so it can be moved to another
  processor, even at runtime.
- The architecture should use simple component interactions to improve
  understanding, confidence, and operability.
- The architecture should include a small, specific set of resource contention
  areas whose resolution is clearly specified and maintained. For example, if
  network utilization is a concern, the architect should provide and enforce
  guidelines for each development team to maintain acceptable network traffic.
  If performance is a concern, the architect should provide and enforce time
  budgets.

## Quality Attributes

A quality attribute (QA) is a measurable or testable property of a system that
indicates how well the system satisfies stakeholder needs beyond its basic
function.

A nonfunctional requirement is generally broader. For example, "the system
must be fast." A quality attribute scenario is measurable: "the system must
respond within 200 milliseconds." These terms are sometimes used
synonymously.

Teams and individuals use different vocabularies, which can lead to
disagreement over whether a problem or solution addresses one quality
attribute or another.

Quality attributes can be dynamic or static.

### Quality Attribute Scenario

A scenario has six parts:

- Stimulus: An event or action that occurs.
- Source of stimulus: The entity that generates the stimulus.
- Response: The activity performed after the stimulus.
- Response measure: The measurable result or threshold.
- Environment: The conditions in which the stimulus occurs.
- Artifact: The system component or element affected.
