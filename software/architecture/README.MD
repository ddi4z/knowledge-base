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
