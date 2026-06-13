[README.md](https://github.com/user-attachments/files/28914295/README.md)
# ObjectPortal Protocol

*A lightweight object-addressing layer for agentic AI.*

ObjectPortal Protocol proposes a simple layer after agent-to-agent task exchange: when agents produce useful context, plans, receipts, memories, or artifacts, that residue should have a durable place to live.

A2A moves tasks between agents. ObjectPortal gives the resulting context a place to live.

## Core thesis

AI chats produce useful residue: plans, decisions, reminders, provenance, object states, recovery points, and future tasks.

Today, much of that residue remains trapped inside chats, logs, screenshots, or temporary context windows.

ObjectPortal makes personal, project, and real-world objects addressable so AI systems can attach context to the things humans actually organize life around.

```text
Chat
→ Provenance
→ Residue
→ Addressable Object
→ Object Cluster
→ Agentic Habitat
```

## Why this matters

Agents do not only need tools. They need durable context anchors.

Humans do not live inside chats. Humans live through objects, projects, places, documents, trips, homes, devices, workflows, and relationships.

A travel plan may involve:

- passport
- suitcase
- clothing
- flights
- hotel
- plants
- fridge
- calendar
- budget

Each item can become an addressable object with state, provenance, permissions, tasks, and recoverability.

## Minimal object address grammar

```text
/o/passport
/o/passport/state.json
/o/suitcase
/o/suitcase/state.json
/o/suitcase/tasks.json
/o/trip/curacao
/o/trip/curacao/residue.json
/o/ps5
/o/ps5/games
/o/fridge
/o/fridge/grocery
```

## Relation to agent systems

ObjectPortal does not replace MCP, A2A, agent frameworks, tool calling, vector databases, or memory stores.

It adds a human-legible object layer:

| Layer | Role |
|---|---|
| MCP | connects agents to tools and data |
| A2A | lets agents delegate and coordinate tasks |
| Trailstate | expresses provenance and route receipts |
| ObjectPortal | gives residue and context an object address |
| Agentic Habitat | the environment formed by many addressable objects |
| Reversible Systems | recovery, rollback, revocation, and return |

## Key concepts

### Addressable Object

A stable object with a canonical address, state, tasks, provenance, permissions, and optional agent access.

### Residue

Useful context produced by AI interaction that should persist after the chat ends.

### Object Cluster

A group of related objects around a life task or project, such as a trip, home, game, work project, or health routine.

### Agentic Habitat

An environment formed when multiple addressable objects accumulate context and become usable by agents.

### Recoverable State

A previous object state that can be inspected, restored, or rolled back.

## Design principles

1. **Object-first, not chat-first**  
   Context should land where it belongs.

2. **Human-legible before agent-optimized**  
   A person should understand what an agent changed.

3. **Residue, not full transcript**  
   Store the useful result, not every word.

4. **Provenance-native**  
   Objects should know where context came from.

5. **Recoverable by default**  
   State should be inspectable, revocable, and restorable.

6. **Lightweight and portable**  
   JSON files and URLs should be enough for a minimal implementation.

## Example

A user asks an AI to plan a trip.

Instead of leaving everything inside the chat, the AI writes useful residue to objects:

```text
/o/trip/curacao/residue.json
/o/passport/state.json
/o/suitcase/tasks.json
/o/clothing/hot-weather.json
/o/plants/watering.json
/o/fridge/pre-travel.json
```

Later, another agent can inspect the trip object and continue from the landed context.

## Repository structure

```text
schema/
  object.schema.json
  residue.schema.json
  habitat.schema.json
  task.schema.json
  permission.schema.json
  trailstate-link.schema.json

examples/
  travel/
    trip-curacao.object.json
    passport.object.json
    suitcase.object.json
    residue.json
    habitat.json

  ps5/
    ps5.object.json
    residue.json

  fridge/
    fridge.object.json
    grocery-residue.json
```

## First-mover claim boundary

This repository does not claim first use of object-oriented programming, digital twins, semantic web objects, provenance, memory stores, agent frameworks, A2A, MCP, object-centric AI, or knowledge graphs.

The proposed contribution is the specific synthesis:

```text
LLM chat residue
+ provenance receipts
+ addressable personal/project objects
+ recoverable object states
+ human-legible agent habitats
```

## Canonical formulation

**ObjectPortal Protocol makes AI-generated residue addressable by attaching it to durable objects that humans and agents can inspect, update, recover, and coordinate around.**

## Status

Experimental reference architecture / protocol sketch.

Version: v0.1  
Year: 2026  
