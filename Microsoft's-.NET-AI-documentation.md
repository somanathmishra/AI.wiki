# Microsoft Learn: AI Learning Roadmap for .NET Developers

## Overview

This learning roadmap is designed for experienced .NET developers
who want to learn Generative AI, Azure OpenAI, RAG, Semantic Kernel,
and AI Agent development.

### Target Roles
- Senior .NET Developer with AI Skills
- Azure AI Developer
- Generative AI Application Developer
- AI Solutions Developer
- Azure AI Cloud Developer

### Existing Technical Knowledge
- C#
- .NET Framework
- .NET Core
- ASP.NET Core Web API
- Angular
- Entity Framework
- LINQ
- SQL Server
- Microsoft Azure

---

# Microsoft Learn Courses

## Step 1: Generative AI Fundamentals

### Course
Introduction to Generative AI and Agents

### Level
Beginner

### Topics
1. Introduction to Artificial Intelligence
2. Generative AI concepts
3. Large Language Models (LLMs)
4. Prompt Engineering
5. AI Agents
6. Responsible AI
7. AI applications

### Learning Objectives
- Understand Generative AI.
- Understand how LLMs work.
- Learn effective prompting techniques.
- Understand AI agents and their applications.
- Explore real-world AI use cases.

### Prerequisites
- Basic programming knowledge
- Basic AI awareness
- Familiarity with ChatGPT or Copilot is helpful

### Microsoft Learn
https://learn.microsoft.com/en-us/training/modules/fundamentals-generative-ai/

### Practical Exercises
- Write prompts for summarization.
- Generate structured JSON responses.
- Compare different prompting techniques.
- Identify common AI limitations.

---

## Step 2: Develop AI Applications Using .NET

### Course
Develop .NET Apps with AI Features

### Level
Beginner to Intermediate

### Topics
1. Introduction to AI development using .NET
2. Azure OpenAI integration
3. Connecting C# applications to AI models
4. Developing AI-powered Web APIs
5. Microsoft.Extensions.AI
6. AI-powered chat applications
7. Processing AI responses
8. Error handling and security

### Learning Objectives
- Integrate AI into .NET applications.
- Connect ASP.NET Core Web APIs to AI models.
- Build AI-powered applications using C#.
- Understand Microsoft.Extensions.AI.
- Develop conversational AI applications.

### Prerequisites
- C# programming
- ASP.NET Core
- REST APIs
- Basic Azure knowledge

### Microsoft Learn
https://learn.microsoft.com/en-us/dotnet/ai/overview

### Practical Project
AI-Powered Chatbot Using ASP.NET Core

Technology Stack:
- ASP.NET Core Web API
- C#
- Azure OpenAI
- Microsoft.Extensions.AI
- Angular

Features:
1. Create chatbot UI using Angular.
2. Develop ASP.NET Core backend APIs.
3. Connect backend to an AI model.
4. Send prompts to the AI service.
5. Display generated responses.
6. Handle errors and API failures.

---

## Step 3: Learn Microsoft Semantic Kernel

### Course
Getting Started with Semantic Kernel

### Level
Intermediate

### Topics
1. Introduction to Semantic Kernel
2. Semantic Kernel architecture
3. Kernel configuration
4. AI service integration
5. Prompt templates
6. Function calling
7. Plugins
8. AI orchestration

### Learning Objectives
- Understand Semantic Kernel architecture.
- Integrate AI models using C#.
- Implement AI functions and plugins.
- Develop intelligent .NET applications.
- Connect business logic with AI functionality.

### Prerequisites
- C#
- .NET Core
- Dependency Injection
- Basic knowledge of LLMs
- REST API concepts

### Microsoft Learn
https://learn.microsoft.com/en-us/semantic-kernel/get-started/quick-start-guide

### Practical Project
AI-Powered Customer Support Assistant

Features:
1. Accept customer questions.
2. Generate AI responses.
3. Integrate existing business APIs.
4. Retrieve customer information.
5. Use function calling.
6. Return contextual responses.

---

## Step 4: Retrieval-Augmented Generation (RAG)

### Course
Build a RAG Application Using .NET

### Level
Intermediate

### Topics
1. Introduction to RAG
2. RAG architecture
3. Document processing
4. Text chunking
5. Vector embeddings
6. Vector databases
7. Azure AI Search
8. Semantic search
9. Retrieval and generation
10. Enterprise document search

### Learning Objectives
- Understand RAG architecture.
- Implement document-based AI applications.
- Generate and use vector embeddings.
- Retrieve relevant business information.
- Integrate Azure AI Search.
- Build enterprise knowledge assistants.

### Prerequisites
- C#
- ASP.NET Core Web API
- Basic Azure knowledge
- Generative AI fundamentals
- Azure OpenAI fundamentals

### Microsoft Learn
https://learn.microsoft.com/en-us/dotnet/ai/get-started-app-chat-template

### Additional Learning
https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview

### Practical Project
Enterprise Document Chat Application

Technology Stack:
- ASP.NET Core Web API
- Angular
- Azure OpenAI
- Azure AI Search
- SQL Server

Features:
1. Upload enterprise documents.
2. Extract text from documents.
3. Prepare document chunks.
4. Index enterprise content.
5. Search relevant documents.
6. Generate contextual AI responses.
7. Display answers with source references.

---

## Step 5: AI Agents and Microsoft Foundry

### Course
Develop AI Agents on Azure

### Level
Intermediate

### Topics
1. Introduction to AI Agents
2. Microsoft Foundry
3. Agent development
4. Agent tools
5. Function calling
6. Agent orchestration
7. Microsoft Agent Framework
8. Multi-agent concepts
9. Model Context Protocol (MCP)
10. Agent deployment

### Learning Objectives
- Understand agent-based applications.
- Build AI agents using Microsoft Foundry.
- Integrate custom tools.
- Connect agents to external APIs.
- Develop AI-driven workflows.
- Understand multi-agent orchestration.

### Prerequisites
- Generative AI fundamentals
- Azure fundamentals
- REST API knowledge
- Basic AI application development

### Microsoft Learn
https://learn.microsoft.com/en-us/training/paths/develop-ai-agents-azure/

### Practical Project
AI-Powered Task Management Assistant

Technology Stack:
- ASP.NET Core Web API
- Angular
- Microsoft Foundry
- Microsoft Agent Framework
- SQL Server

Features:
1. Accept natural-language requests.
2. Identify user intent.
3. Retrieve task information.
4. Create and update tasks through APIs.
5. Execute permitted business operations.
6. Request approval for sensitive actions.
7. Return execution results.

---

# Advanced Learning

## Step 6: Microsoft.Extensions.AI

### Topics
- AI abstractions in .NET
- IChatClient
- AI model integration
- Dependency Injection
- Embeddings
- AI application architecture

### Microsoft Learn
https://learn.microsoft.com/en-us/dotnet/ai/dotnet-ai-ecosystem

---

## Step 7: Model Context Protocol (MCP)

### Topics
- MCP fundamentals
- MCP servers
- MCP clients
- Tool integration
- Connecting AI agents to APIs
- MCP SDK for C#

### Microsoft Learn
https://learn.microsoft.com/en-us/dotnet/ai/get-started-mcp

---

# Recommended Final Project

## Project Name
AI-Powered Enterprise Knowledge Management System

### Architecture

Frontend:
Angular

Backend:
ASP.NET Core Web API

Database:
SQL Server

AI Services:
Azure OpenAI

AI Integration:
Microsoft.Extensions.AI

Search:
Azure AI Search

AI Architecture:
Retrieval-Augmented Generation (RAG)

Agent Framework:
Microsoft Agent Framework

Cloud Platform:
Microsoft Azure

### Functional Requirements

1. User authentication
2. Document upload
3. Document indexing
4. AI-powered document search
5. Chatbot interface
6. Context-aware AI responses
7. Source references
8. Conversation history
9. Error handling
10. Application monitoring

### Learning Outcomes

After completing this project, you should be able to:

- Integrate Generative AI with ASP.NET Core.
- Build AI-powered REST APIs.
- Implement RAG architecture.
- Integrate Azure AI Search.
- Develop AI-enabled Angular applications.
- Understand AI agents.
- Deploy AI applications to Azure.

---

# AI Skills for Resume

Add these skills after gaining hands-on experience.

## Generative AI
- Generative AI
- Large Language Models (LLMs)
- Prompt Engineering
- Azure OpenAI

## AI Development
- Microsoft.Extensions.AI
- Semantic Kernel
- Microsoft Agent Framework
- AI Agent Development

## AI Architecture
- Retrieval-Augmented Generation (RAG)
- Vector Embeddings
- Vector Search
- Semantic Search

## Microsoft Azure
- Azure AI Search
- Microsoft Foundry
- Azure OpenAI
- Azure App Service

---

# Recommended Certifications

## Microsoft Certified:
Azure AI Cloud Developer Associate

Exam:
AI-200

Official Certification:
https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-cloud-developer-associate/

Official Study Guide:
https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-200

Preparation Course:
https://learn.microsoft.com/en-us/training/courses/ai-200t00/

### AI-200 Focus Areas
- Azure containerized applications
- Azure data management services
- Azure service integration
- Azure monitoring and security
- Python programming
- Vector databases

---

# Learning Progress Tracker

- [ ] Generative AI Fundamentals
- [ ] Prompt Engineering
- [ ] LLM Fundamentals
- [ ] Azure OpenAI Integration
- [ ] Microsoft.Extensions.AI
- [ ] AI Chatbot Using ASP.NET Core
- [ ] Semantic Kernel
- [ ] Function Calling
- [ ] RAG Architecture
- [ ] Vector Embeddings
- [ ] Azure AI Search
- [ ] Enterprise Document Chatbot
- [ ] Microsoft Foundry
- [ ] AI Agents
- [ ] Microsoft Agent Framework
- [ ] Model Context Protocol
- [ ] Final AI Project
- [ ] AI-200 Certification Preparation

---

# Career Goal

Senior Software Engineer
Specializing in:

.NET Core | ASP.NET Core | C# | Angular |
Microsoft Azure | Generative AI |
Azure OpenAI | RAG | AI Agents