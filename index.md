---
layout: default
title: Applied AI Engineer
---

[LinkedIn](https://www.linkedin.com/in/byeretzian) · [GitHub](https://github.com/byeretzian) · [Resume (PDF)](assets/Barrett_Yeretzian_Resume.pdf)

Applied AI engineer with 8 years in software and data engineering, including 5+ years on Azure. I build enterprise AI agents and the platforms that deploy them: self-service provisioning through pull requests, Entra ID access control, Teams distribution, and cost attribution. Hands-on in Python, TypeScript, LangGraph, Azure AI Foundry, Databricks, and Terraform, from architecture through production support.

## About

I'm Lebanese Armenian, from Los Angeles, and my culture means a lot to me. I'm now based in Spain and open to global remote roles. I like the part of AI work that happens after the demo: access control, deployment, cost, and the details that decide whether people keep using an agent. I'm also a big electronic music fan, and I'd love to put these skills into something meaningful in that world.

## Projects

### MCP and agent portals with group-based access

**Problem:** As MCP servers and Azure AI Foundry agents multiplied, people needed one place to find the ones they were allowed to use, without admins handing out access one by one.

**What I built:** Two FastAPI portals that use Entra ID app registrations to sign users in. Each user automatically sees only the MCP servers and Azure AI Foundry projects and agents they have access to through Azure RBAC. MCP servers are separated by environment, so development and production tools stay apart.

**Stack:** Python, FastAPI, Entra ID app registrations, Azure RBAC, Azure AI Foundry, MCP

### Self-service agent platform: one YAML, Azure or Databricks

**Problem:** Every new RAG agent needed the same infrastructure, access setup and Teams rollout done by hand.

**What I built:** Teams describe an agent in a YAML file and open a pull request. The pipeline runs Terraform plan, waits for an admin's approval, then applies. Each agent is installed in Teams for its intended Entra group only, and its Azure resources are tagged to the owning team for cost attribution. A single YAML setting switches the deployment between Azure and Databricks.

**Stack:** Terraform, GitHub Actions, Azure AI Foundry, Azure AI Search, Azure Bot, Microsoft Graph, Databricks, LangGraph, Python

### Streaming Kafka data into Databricks

**Problem:** Teams needed Databricks tables that stayed current with event data arriving through Kafka.

**What I built:** I wrote PySpark Structured Streaming consumers for Kafka (Confluent) and used Delta Live Tables to keep the tables up to date, while the team configured the connectors. On top of the data I built a Genie semantic layer so people can ask questions in plain language.

**Stack:** Kafka (Confluent), PySpark Structured Streaming, Delta Live Tables, Databricks, Genie

## Experience

### Honda Racing Corporation (USA)

**Engineer II, Data Analytics** · Mar 2023 – Present

- Built a self-service AI agent platform: teams define an agent in YAML and open a PR that runs Terraform plan, waits for admin approval, then applies. Prompt changes reuse that flow and teardown is automated.
- Automated each agent's rollout: an Azure Bot installed in Teams via Microsoft Graph for the intended Entra ID group only, with each deployment's Azure resources tagged to the owning team for cost attribution.
- Built MCP and agent portals with Entra ID sign-in that show users only the MCP servers and Azure AI Foundry agents their groups allow, with MCP servers separated by environment.
- Built a human-in-the-loop LangGraph agent that drafts engineering test plans from historical reports and Genie NL-to-SQL; users refine the plan in chat, then edit it in a spreadsheet grid before committing.

**Engineer I, Data Analytics** · Jan 2019 – Mar 2023

- Replaced a file-based modeling workflow with a self-service Angular/Node.js app where domain engineers pick training data, features, and hyperparameters, train scikit-learn models, and save approved ones.
- Designed its central SQL database in Azure with EF Core Code First, and deployed the Docker services to Azure Container Apps and App Services through GitHub Actions with automated checks.
- Built a Python library that cleans raw time-series event data and generates standard plots and statistics for engineers and internal customers.

## Skills

- **AI & Agents:** LangGraph, LangChain, RAG, vector search, MCP servers, LLM tool calling, OpenAPI, Azure AI Foundry, Azure AI Search
- **Engineering:** Python, TypeScript, JavaScript, Node.js, REST APIs, Angular, C#, SQL, EF Core
- **Cloud & Delivery:** Azure, Docker, Terraform, GitHub Actions, CI/CD, Container Apps, App Services
- **Data & Evaluation:** Databricks, Genie, Unity Catalog, Agent Bricks, MLflow, retrieval testing, Cosmos DB, Kafka/Confluent, scikit-learn

## Education

**University of California, Santa Barbara** · B.S. Actuarial Science, 2018
