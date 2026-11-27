# LangGraph

## Agent control and reliability

Two common agent patterns are router-based agents and fully autonomous agents. A router follows predefined routes, while a fully autonomous agent can choose actions dynamically based on its available tools.

Greater autonomy can make an agent's behavior less predictable and may reduce application reliability. LangGraph provides mechanisms to add control and support reliability while building more autonomous workflows.

![A router-based agent compared with a fully autonomous agent](router-vs-autonomous-agents.png)

The diagram illustrates the relationship between agent control and application reliability, and how LangGraph can help balance them.

![Agent control and application reliability with LangGraph](langgraph-control-reliability.png)

LangGraph supports this with features such as:

- Persistence
- Streaming
- Human-in-the-loop interaction
- Controllability

## Graph structure

In LangGraph, nodes are Python functions that receive the current state and return state updates. The state is defined by a schema and is often represented by a dictionary or a custom type.

A routing function can inspect the state and return the name of the next node. For example:

```python
from langgraph.graph import END, START, StateGraph

builder = StateGraph(State)  # State is the graph's state schema.
builder.add_node("node_1", node_1)
builder.add_node("node_2", node_2)
builder.add_node("node_3", node_3)

builder.add_edge(START, "node_1")
builder.add_conditional_edges("node_1", routing_function)
builder.add_edge("node_2", END)
builder.add_edge("node_3", END)

graph = builder.compile()
```

Here, `routing_function` returns the name of the next node, such as `"node_2"` or `"node_3"`. The state schema, node functions, and routing function must be defined separately.

The compiled graph can be visualized with LangGraph's graph visualization utilities and run with an initial state:

```python
graph.invoke(initial_state)
```
