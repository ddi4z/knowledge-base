# Microsoft Foundry and AI Fundamentals

## AI Models and Application Data

Machine learning (ML) models are the engines inside AI applications. Consider the distinction between model-powered and dynamic behavior.

![AI and machine learning quiz](ai-vs-ml-quiz.png)

An Azure tenant is an organization's home base and identity in Microsoft's cloud. Each tenant is separate and secured from others. Think of a tenant as an apartment in a large building: Microsoft provides the building, while each organization has its own rooms, locks, and controls.

![Azure tenant, subscription, resource group, and resource hierarchy](azure-tenant-subscription-resource-hierarchy.png)

Security and networking are foundational to AI applications. Role-based access control (RBAC) helps manage access.

AI applications can use several types of data:

- **Training data** teaches the model patterns.
- **Inference input data** is real-time input from a user or system.
- **Model output data** contains predictions or generated responses.
- **Application state** supports continuity for a user.
- **System and configuration data** determines how the application behaves.
- **Logs and telemetry** support monitoring and optimization.
- **Security and access data** supports authentication and authorization.

## Microsoft Foundry Resources and Models

Microsoft Foundry is a platform as a service (PaaS). To get started, create a Foundry resource, which provides model hosting and services for applications and agents. You can create a resource in the Azure portal or Foundry portal, or programmatically using scripts.

Each resource can contain projects, which act as workspaces. The resource is used for areas such as models, deployments, and monitoring; the project is used for agents, evaluations, and files.

Foundry resources can be accessed through APIs and should be accessed securely. Although APIs are available, SDKs are preferred.

Models are available directly from Azure and from partners and the community. Models hosted by Microsoft under Microsoft Product Terms offer close Azure integration, enterprise-grade service level agreements (SLAs), preconfigured security, and alignment with compliance requirements.

![Model recommendations by task](foundry-model-recommendations.png)

Deployment parameters that you can customize in Foundry include:

- **Deployment type**, such as standard, global batch, or regional provisioned throughput, which determines where and how inference is processed. Deployment types are tied to throughput and data-processing requirements.
- **Model version**
- **Tokens-per-minute (TPM) rate limit**

Limits differ by model family. For example, high-end reasoning models such as DeepSeek R1, Grok, and large Llama models may have high TPM ceilings. Specialized or image models often use capacity units instead of TPM.

When you deploy a model in Foundry:

- Foundry allocates the compute resources needed to run it, including CPUs, GPUs, memory, networking, and scaling rules.
- An API endpoint is created so you can securely invoke the model through the OpenAI Responses API, with management API checks used for validation.
- The configuration, such as the model version, response style, and safety settings, is set.
- Monitoring and logging become active to track usage metrics, performance, latency, errors, and costs.

## Model Playground and Client Applications

The Foundry playground lets you configure model parameters that affect runtime behavior, performance, and cost. In its settings, you can configure values such as temperature, maximum output tokens, and system instructions. In the chat interface, you can submit prompts and view model responses. The interface also provides equivalent code that you can use for testing.

A lightweight client application collects user input, calls a remote service or API, and displays the results without requiring heavy UI frameworks, complex backend logic, or many local dependencies.

![Client application quiz](foundry-client-application-quiz.png)

## Agents and Knowledge

Agents are applications built with generative AI models. Agentic AI moves beyond one-off prompts to define consistent, workflow-like behavior that can be reused across apps, experiences, and services.

An agent in Microsoft Foundry is a packaged, reusable AI component that brings together a model, instructions, and tools it can use. Tools can be configured centrally in the Foundry Tool Catalog, where you can discover and manage them.

![Microsoft Foundry agent playground](foundry-agent-playground.png)

Knowledge lets the model access and retrieve external content, such as documents, datasets, and internal sites, through retrieval-augmented generation (RAG). In the playground, Foundry uses retrieval pipelines to:

- Ingest and index content.
- Search content and ground responses in it.
- Make answers more accurate, traceable, and domain-specific.

Foundry agents can include instructions, tools, knowledge, memory, and guardrails. To call an existing agent, use its identifier, which is available in the exported environment variables.

![Exported agent environment variables](foundry-agent-environment-variables.png)

```python
agent = project_client.agents.get(agent_name="myAgent")

response = openai_client.responses.create(
    input=[{"role": "user", "content": "Tell me what you can help with."}],
    extra_body={"agent": {"name": agent.name, "type": "agent_reference"}},
)
```

![Foundation model quiz](foundry-foundation-model-quiz.png)
![Model playground benefits quiz](foundry-model-playground-benefits-quiz.png)
![Publishing an agent quiz](foundry-publish-agent-quiz.png)
