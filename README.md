# triebwerk

An open engine you own.

The corporate workspace got enshittified: locked, shrinking, per-seat. Every feature you relied on became a tier, every export a paywall, every seat a recurring toll. This is the other answer — an engine that runs on your machine, expands in any direction through adapters, and owes nobody a subscription. Every open ship is a vote against enshittification.

## What it is

A one-slot local-AI workbench. One GPU, one model slot, one queue — and a kernel that admits work against it instead of letting everything fight for the card:

- **Gate / queue admission control** — a single model slot behind a gate; jobs and leases queue against it, unload waits for in-flight calls, the next call restarts the engine. One slot, coordinated, never contended.
- **MCP-first** — every capability is an MCP tool. The engine is a server; agents, scripts and phones are clients. No plugin SDK to learn, no UI to own.
- **Dossier / fact history** — master data (addresses, tax ids, IBANs, contacts) as dated facts with source and verified date. A new value ends the old one; nothing is deleted, history is the record.

## Adapters

The engine is the core; everything domain-specific is an adapter. The seam is documented; the zwerk adapter (the business app that consumes this engine) stays private. Point it at your own domain and it becomes your workbench.

## Status

Ship #1 of the Quintlabs cadence: one small real tool a month, open. The engine is live on the Tower and runs daily work — cases, mail, finances, hardware, the hunt — through the MCP tools above.

*Quintlabs — the one-person local-AI factory in Berlin.*
