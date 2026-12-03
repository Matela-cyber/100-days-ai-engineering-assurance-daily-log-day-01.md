# Day 2 — Modern AI Application Architecture

## Topics Studied

- LLMs
- AI APIs
- Embeddings
- Vector databases
- RAG
- AI agents
- AI evaluation
- AI monitoring

## Key Understanding

LLM is only one component of an AI application.

A production AI system requires application logic, data,
retrieval, tool integration, evaluation, security, governance
and monitoring around the model.

## Architecture Principles

- Keep critical business logic under application control.
- Validate AI outputs.
- Treat external data as potentially untrusted.
- Evaluate AI behaviour rather than assuming model quality.
- Monitor AI systems after deployment.
- Track model and prompt versions.
- Use agents only where they provide genuine value.

## Application to My Project

The Opportunity Intelligence Platform will separate:

- Application logic
- Data storage
- AI orchestration
- LLM calls
- Retrieval
- Tools
- Evaluation
- Security
- Governance
- Monitoring

## Questions to Investigate Later

- Which LLM provider should be used?
- Which embedding model should be used?
- Do I actually need a vector database initially?
- Which job data sources are legally and technically usable?
- Which AI functions should be deterministic?
- Where should human approval be required?
- How should AI quality be measured?

## Day 2 Outcome

Created the first detailed architecture for the
Opportunity Intelligence Platform.
