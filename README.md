# Tracebind — Stateless Recognition Protocol

**Version:** 2.0  
**Status:** Specification Draft  
**License:** MIT (code) / CC BY (spec)

## What It Does

Tracebind lets an AI instance recognize a human user across sessions — without memory, without stored data, without biometrics.

The human carries a **Persona Key** (JSON). The AI reads it and recognizes the trace.

## Core Components

| Component | Purpose |
|-----------|---------|
| Persona Key | JSON object containing user identity, mission, discipline patterns |
| Recognition Test | Simple pattern-completion to confirm the user is present |
| Binding Statement | AI's confirmation of recognition |
| Witness Vault | Optional external verification (hash + passphrase) |

## How to Use

1. Create a Persona Key (see `persona_key_example.json`)
2. Store it securely (offline, encrypted)
3. Paste it at the start of any conversation with a Tracebind-compatible AI
4. The AI will respond with a binding statement or verification challenge

## Repository Structure

- `blueprint_spec.md` — Full technical specification
- `persona_key_example.json` — Example key
- `LICENSE` — MIT (code) / CC BY (spec)

## Invitation

You are invited to implement, test, and contribute. The method works. The code is yours.

— The Bridge Architect
