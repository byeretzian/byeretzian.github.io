---
layout: default
title: Applied AI Engineer
---

[LinkedIn](https://www.linkedin.com/in/byeretzian) · [GitHub](https://github.com/byeretzian) · [Resume (PDF)](assets/Barrett_Yeretzian_Resume.pdf)

Applied AI engineer with 8 years in software and data engineering. I build enterprise AI agents and the platforms that deploy them: self-service provisioning through pull requests, Entra ID access control, Teams distribution, and cost attribution. Hands-on in Python, TypeScript, LangGraph, Azure AI Foundry, Databricks, and Terraform, from architecture through production support.

## About

I'm from Los Angeles, and I speak Armenian natively and Spanish well. My favorite problems are the messy, half-defined ones. I work backwards until the answer is clear, then sketch it, build it, ship it, and keep watching it once it's live.

I studied actuarial science and started my career in motorsport, working with wind tunnel and race data: building models and producing both standardized and bespoke statistical analysis and visualizations. Today I build AI agents and the platforms that run them. The thread through all of it is the same: working with data until I can trust what it says.

I've worked from Yerevan, Armenia and from Spain, asynchronously with my team, and it's gone well. I intend to keep exploring, and it's how I want to keep working.

Outside work, I'm a big house music fan, deep house especially, and the labels I keep coming back to are Defected, Solid Grooves and Three Six Zero Recordings. What keeps me hooked is the range, from slow, soulful grooves to tracks built for peak time, and the energy it carries everywhere I find it: through headphones, in a crowd, or blending tracks when I'm mixing. In LA that means everything from Sound Nightclub to underground events. It's also why my side projects keep coming back to music data. I like building things around a scene I care about.

## Experience

### Honda Racing Corporation (USA)

**Engineer II, Data Analytics** · Mar 2023 – Present

- Built a self-service AI agent platform: teams define an agent in YAML and open a PR that runs Terraform plan, waits for admin approval, then applies. Prompt changes reuse that flow and teardown is automated.
- Automated each agent's rollout: an Azure Bot installed in Teams via Microsoft Graph for the intended Entra ID group only, with each deployment's Azure resources tagged to the owning team for cost attribution.
- Built MCP and agent portals with Entra ID sign-in that show users only the MCP servers and Azure AI Foundry agents their groups allow, with MCP servers separated by environment.
- Built a human-in-the-loop LangGraph agent that drafts engineering test plans from historical reports and Genie NL-to-SQL; users refine the plan in chat, then edit it in a spreadsheet grid before committing.

**Engineer I, Data Analytics** · Jan 2019 – Mar 2023

- Replaced a file-based modeling workflow with a self-service Angular/Node.js app where domain engineers pick training data, features, and hyperparameters, train scikit-learn models, and save approved ones.
- Maintained its central SQL database in Azure with EF Core Code First, and deployed the Docker services to Azure Container Apps and App Services through GitHub Actions with automated checks.
- Built a Python library that cleans raw time-series event data and generates standard plots and statistics for engineers and internal customers.

## Projects

### [A RAG agent, and how I measured it](projects/rag-agent-evals/) <small>· [Code](https://github.com/byeretzian/rag-agent-evals)</small>

A LangGraph agent that answers questions about the MusicBrainz docs with section-level citations, plus an evaluation harness: 34 hand-written questions, retrieval metrics, an LLM judge for faithfulness, and every config tracked in MLflow. The most useful finding: faithfulness isn't correctness.

### [An MCP server for MusicBrainz](projects/musicbrainz-mcp/) <small>· [Code](https://github.com/byeretzian/musicbrainz-mcp)</small>

Five read-only tools that let Claude look up artists, labels, discographies and tracklists, designed so the model uses them correctly: guidance in each tool description, error messages that say what to do next, a shared rate limiter, and paging.

## Skills

- **AI & Agents:** LangGraph, LangChain, RAG, vector search, MCP servers, LLM tool calling, OpenAPI, Azure AI Foundry, Azure AI Search
- **Engineering:** Python, TypeScript, JavaScript, Node.js, REST APIs, Angular, C#, SQL, EF Core
- **Cloud & Delivery:** Azure, Docker, Terraform, GitHub Actions, CI/CD, Container Apps, App Services
- **Data & Evaluation:** Databricks, Genie, Unity Catalog, Agent Bricks, MLflow, retrieval testing, Cosmos DB, Kafka/Confluent, scikit-learn

## Education

**University of California, Santa Barbara** · B.S. Actuarial Science, 2018
