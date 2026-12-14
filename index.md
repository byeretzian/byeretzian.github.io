---
layout: default
title: Applied AI Engineer
---

[LinkedIn](https://www.linkedin.com/in/byeretzian) · [GitHub](https://github.com/byeretzian) · [Resume (PDF)](assets/Barrett_Yeretzian_Resume.pdf)

Applied AI engineer with 8 years in software and data engineering, including 5+ years on Azure. I build enterprise AI agents and the platforms that deploy them: self-service provisioning through pull requests, Entra ID access control, Teams distribution, and cost attribution. Hands-on in Python, TypeScript, LangGraph, Azure AI Foundry, Databricks, and Terraform, from architecture through production support.

## About

I'm a Lebanese Armenian engineer from Los Angeles. The work I enjoy most starts with a problem that's still a bit abstract. I work backwards from it to a solution, then draft it, design it, deploy it, and keep monitoring it once people depend on it.

One thing I'm proud of is making asynchronous work actually work. I've lived and worked in different parts of the world while shipping with my team, and I want to keep working that way.

Outside of work, I'm passionate about food, MMA, and electronic music.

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
