# Agent Communication Protocols

Version: 0.1

Status: Research Document

Priority: High

Purpose:
To research how agents communicate with each other in multi-agent systems, evaluate different communication approaches, and define how Damascus agents should exchange information.

---

# Executive Summary

When multiple agents work together, they need to communicate.

Communication sounds simple but it is one of the hardest problems in multi-agent systems.

Poor communication leads to:

* Duplicated work
* Conflicting decisions
* Wasted resources
* Slower execution
* Confusing results

Good communication leads to:

* Coordinated effort
* Clear decisions
* Efficient execution
* Better outcomes

This document explores different approaches and recommends how Damascus should handle agent communication.

---

# Why Communication Matters

Consider a simple task:

"Build a REST API for user management."

With good communication:

Planner Agent
→ Creates plan
→ Shares plan with Architect Agent

Architect Agent
→ Designs API structure
→ Shares design with Coder Agent

Coder Agent
→ Implements API
→ Shares code with Reviewer Agent

Reviewer Agent
→ Reviews code
→ Shares feedback

Each agent builds on the work of the previous one.

---

With bad communication:

Planner Agent
→ Creates plan (not shared clearly)

Architect Agent
→ Designs different API (missed the plan)

Coder Agent
→ Implements wrong design

Reviewer Agent
→ Confused by mismatched code

The task fails even though each agent individually works fine.

---

# Communication Approaches

## Approach 1: Shared State

All agents read and write to a shared data store.

How it works:

Agent A writes to shared state
↓
Agent B reads from shared state
↓
Agent B writes updated state
↓
Agent C reads updated state

Example:

A shared document that every agent can read and edit.

Advantages:

* Simple to understand
* Easy to implement
* Natural for sequential workflows
* Good observability (you can inspect the state)

Disadvantages:

* Can become messy with many agents
* Conflicts when agents write at the same time
* Hard to scale to large teams

Used by:

LangGraph (primary approach)

Damascus relevance:

This is the recommended approach for V1.

LangGraph already provides excellent shared state management.

---

## Approach 2: Message Passing

Agents send messages directly to each other.

How it works:

Agent A sends message to Agent B
↓
Agent B processes message
↓
Agent B sends message to Agent C

Example:

Like email between team members.

Advantages:

* Agents remain independent
* Natural for parallel work
* Scales well
* Clear communication boundaries

Disadvantages:

* More complex to implement
* Harder to track conversation history
* Risk of message loops

Used by:

AutoGen (primary approach)

Damascus relevance:

Useful for future parallel agent teams.

---

## Approach 3: Event-Driven Communication

Agents publish events. Other agents subscribe to events they care about.

How it works:

Agent A completes research
↓
Publishes "ResearchCompleted" event
↓
Agent B (subscribed to research events) receives event
↓
Agent B starts architecture work

Example:

Like a notification system. Agents announce what they did. Other agents listen for announcements they care about.

Advantages:

* Very loose coupling (agents do not need to know about each other)
* Easy to add new agents
* Natural for complex workflows
* Good for observability
* Scales very well

Disadvantages:

* Harder to debug
* Order of events can be tricky
* Need an event system (like NATS)

Used by:

Enterprise microservice systems

Damascus relevance:

Damascus already has an Event Bus in its architecture.

Event-driven communication aligns perfectly with Damascus design.

Recommended for inter-subsystem communication.

---

## Approach 4: Blackboard Pattern

A central "blackboard" holds the problem state. Agents read the blackboard, contribute solutions, and update it.

How it works:

Blackboard holds problem description
↓
Agent A reads blackboard, adds research
↓
Agent B reads blackboard, adds design
↓
Agent C reads blackboard, adds code

Example:

Like a physical whiteboard in a meeting room that everyone writes on.

Advantages:

* Very intuitive
* Works well for open-ended problems
* Agents can contribute asynchronously

Disadvantages:

* Can become disorganized
* Needs a controller to manage contributions
* Hard to scale

Damascus relevance:

Similar to shared state but more flexible.

Could be useful for research and brainstorming workflows.

---

## Approach 5: Hierarchical Communication

Agents communicate through a manager agent that coordinates everything.

How it works:

Manager Agent
↓ assigns task to
Worker Agent A
↓ reports back to
Manager Agent
↓ assigns next task to
Worker Agent B

Example:

Like a project manager who assigns tasks and collects results.

Advantages:

* Clear chain of command
* Easy to understand
* Good for structured tasks

Disadvantages:

* Manager becomes a bottleneck
* Single point of failure
* Manager may not understand all tasks

Used by:

CrewAI (manager mode)

Damascus relevance:

Useful for some workflows.

Should not be the only approach.

---

# Agent-To-Agent Protocol (A2A)

A2A is an emerging standard for agent-to-agent communication.

While MCP handles how agents talk to tools, A2A handles how agents talk to each other.

Key concepts:

* Agent Cards: Public descriptions of what an agent can do
* Task Objects: Shared representations of work items
* Streaming: Real-time communication between agents

Current status (2026):

A2A is still early but gaining attention.

Damascus should monitor A2A development and consider future adoption.

---

# The Damascus Communication Architecture

Damascus should use a layered communication approach:

## Layer 1: Within Workflows (Shared State)

Agents inside the same workflow communicate through LangGraph shared state.

This is the primary communication method for V1.

Example:

Research Node
→ writes findings to state
→ Architecture Node reads findings from state

---

## Layer 2: Between Subsystems (Event Bus)

Damascus subsystems communicate through the Event Bus (NATS).

Example:

Workflow System
→ publishes "WorkflowCompleted" event
→ Memory System captures results
→ Evolution Engine evaluates performance

---

## Layer 3: Between Workflows (Memory)

Different workflows communicate indirectly through shared memory.

Example:

Workflow A discovers a useful technique
→ Stores it in procedural memory
→ Workflow B retrieves it later

---

## Layer 4: Between Damascus Instances (Future)

Future versions may need Damascus instances to communicate.

A2A protocol could serve this purpose.

---

# Communication Data Structures

## Workflow Context

The data shared between agents within a workflow.

Contents:

* task description
* current progress
* intermediate results
* decisions made
* resources available
* constraints
* agent outputs

---

## Event Message

The data sent through the Event Bus.

Contents:

* event type
* source system
* timestamp
* payload
* correlation ID (for tracing)

---

## Memory Record

The data stored for cross-workflow communication.

Contents:

* content
* memory type (episodic, semantic, procedural, evolution)
* relevance score
* creation time
* source workflow
* tags

---

# Communication Principles For Damascus

## Principle 1: Prefer Structured Data Over Natural Language

Agents should exchange structured data whenever possible.

Bad:

"I found that FastAPI works well for this project because it supports async and has good documentation."

Better:

```
{
  "finding": "framework_recommendation",
  "recommendation": "FastAPI",
  "reasons": ["async_support", "documentation_quality"],
  "confidence": 0.92
}
```

Structured data is easier to process, validate, and act on.

---

## Principle 2: Every Communication Should Be Traceable

All messages should include:

* Who sent it
* When it was sent
* What workflow it belongs to
* What triggered it

This supports observability and debugging.

---

## Principle 3: Communication Should Be Observable

The Event Bus and shared state should be inspectable.

Users and operators should be able to see what agents are telling each other.

This supports transparency and trust.

---

## Principle 4: Minimize Communication

More communication is not better communication.

Agents should share what is needed.

They should not flood each other with unnecessary information.

---

## Principle 5: Handle Failures Gracefully

What happens when a message is lost?

What happens when an agent does not respond?

The communication system must handle these cases.

Strategies:

* Timeouts
* Retries
* Fallback responses
* Error events

---

# Risks

## Communication Overhead

Too much communication slows everything down.

Solution:

Send structured summaries, not raw data.

---

## Message Loops

Agent A asks Agent B, Agent B asks Agent A. System freezes.

Solution:

Maximum hop limits. Loop detection. Timeout policies.

---

## Stale Information

Agent reads old state that has been updated.

Solution:

Version numbers on state. Timestamps on messages.

---

## Communication Failure

Network or system issues prevent message delivery.

Solution:

NATS provides message persistence. LangGraph provides state checkpointing.

---

# Key Insight

Most multi-agent systems focus on what agents do.

Damascus should also focus on how agents communicate.

Communication architecture is as important as agent architecture.

A system with excellent agents but poor communication will underperform a system with good agents and excellent communication.

For Damascus V1, the combination of LangGraph shared state (within workflows) and NATS event bus (between subsystems) provides a strong foundation.

Future versions can expand to include A2A for cross-instance communication.

---

# Open Research Questions

1. How should workflow context be structured for maximum agent efficiency?
2. What is the optimal amount of information to share between agents?
3. How should conflicting agent outputs be resolved?
4. How should communication patterns be benchmarked?
5. Should communication patterns themselves be subject to evolution?
6. How should A2A integration be evaluated?

These questions will influence future Agent Layer and Event System architecture documents.
