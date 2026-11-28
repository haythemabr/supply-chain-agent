# Supply Chain Agentic System

**A Java 21 engineering reference for building reliable AI agents using CoALA, LangChain4j, and LangGraph4j.**

[![Java](https://img.shields.io/badge/Java-21-orange)](https://www.oracle.com/java/)
[![LangChain4j](https://img.shields.io/badge/LangChain4j-AI%20Integration-blue)](https://docs.langchain4j.dev/)
[![LangGraph4j](https://img.shields.io/badge/LangGraph4j-Agent%20Orchestration-purple)](https://github.com/bsorrentino/langgraph4j)

## Overview

This repository implements an agentic supply-chain application as an executable engineering reference for studying how cognitive architectures and agent mechanisms can be translated into a structured Java system.

The project is grounded in two complementary foundations:

- **CoALA (Cognitive Architectures for Language Agents):** a framework for understanding agent architecture through memory, actions, and decision-making.
- **Fan & Lan's analysis of LLM-agent mechanisms:** a mechanism-oriented perspective on how agent capabilities can be designed and implemented.

Rather than treating an agent as a simple prompt-and-response loop, this project explores how to engineer agents that maintain state, retrieve and use memories, plan actions, handle impasses, preserve intentions, and recover from uncertain outcomes.

The supply-chain domain provides a concrete environment in which these ideas can be implemented and tested.

## What This Project Demonstrates

The implementation explores several interconnected engineering concerns:

- **Cognitive architecture:** explicit separation of memory, decision-making, internal actions, and external actions.
- **Structured memory:** working, episodic, semantic, and procedural memory.
- **Memory retrieval:** relevance and utility considerations for selecting information.
- **Planning and reasoning:** sequential reasoning and bounded search-inspired approaches.
- **Impasses and recovery:** representing unresolved situations and routing them through explicit resolution paths.
- **Workspace management:** competition for access to the agent's active reasoning context.
- **Intention management:** distinguishing persistent intentions from the methods used to execute them.
- **Governance:** controlling which actions are permitted and under what conditions.
- **Reliable execution:** handling uncertain outcomes, reconciliation, and observations without blindly repeating potentially completed actions.

The implementation is accompanied by tests that examine both individual components and important end-to-end execution paths.

## Architecture and Technology

| Technology | Responsibility |
|---|---|
| Java 21 | Application language and runtime |
| LangChain4j | Language-model integration and related abstractions |
| LangGraph4j | Graph-based workflow orchestration |
| Maven | Build and dependency management |
| PostgreSQL | Durable persistence where configured |

The responsibilities of the frameworks are deliberately separated:

- **LangGraph4j** coordinates application workflow, state transitions, execution cycles, and graph composition.
- **LangChain4j** provides language-model integration and related capabilities.
- **Domain services** enforce business rules, feasibility, and action authority.
- **Cognitive components** implement memory, retrieval, planning, and decision-making as independently testable application components.

The orchestration framework is not treated as the implementation of every reasoning algorithm. Planning and decision-making remain explicit components with their own responsibilities.

## Domain: Supply-Chain Simulation

The application uses a deterministic supply-chain simulation to exercise agent behavior.

The simulated environment provides a controlled setting for examining decisions and their consequences without depending on live external business systems.

This makes it possible to test important execution scenarios, including:

- Planning a supply-chain operation.
- Requesting and processing approval.
- Executing an authorized inventory reservation.
- Handling a lost acknowledgement.
- Representing an uncertain external outcome.
- Reconciling the outcome without blindly redispatching the action.
- Incorporating new observations into a subsequent decision cycle.

**Important:** This repository does not connect to live ERP, warehouse, supplier, carrier, or order-management systems. The simulator is an intentional part of the engineering reference.

## Design Principles

The implementation follows several principles:

1. **Explicit responsibilities:** cognitive architecture, orchestration, domain logic, and model integration have distinct responsibilities.
2. **Domain authority:** an LLM or workflow graph does not independently establish business truth or authorize domain actions.
3. **Controlled execution:** external actions are subject to explicit validation and authorization.
4. **Recoverability:** uncertain outcomes are represented explicitly rather than treated automatically as failures or successes.
5. **Testability:** important mechanisms are designed to be examined independently and through integration tests.
6. **Traceability:** implementation decisions are connected to architectural concepts and agent mechanisms.

## Getting Started

### Prerequisites

- Java 21
- Git
- A compatible operating system with a shell
- Internet access for the initial Maven dependency downloads

### Clone the Repository

```bash
git clone https://github.com/haythemabr/supply-chain-agent.git
cd supply-chain-agent
