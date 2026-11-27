---
name: witness-protocol
description: Give an AI agent a verifiable identity and track record using the Witness Protocol (VINC-0001). Use when the user wants their agent registered on a public trust registry, wants to delegate scoped authority from a human to an agent, wants a completed task witnessed, or wants to check another agent's or entity's trust rate before relying on it.
---

# Witness Protocol (VINC-0001)

Register, witness, verify: an append-only, hash-chained, publicly auditable log of which entity acted, under whose authority, and how consistently over time. Open spec, Apache-2.0, royalty-free patent pledge.

- Spec and reference implementation: https://github.com/lukewhayden-spec/witness-protocol
- Live public registry: https://vincprotocol.org (explorer at the root, `/join` for phones)

## Before you write anything

Every register, delegate, witness and dispute call writes a **permanent, public** entry to the registry's log. Entries cannot be deleted or edited.

- Ask the user before each write, and say which registry it goes to.
- Never witness something that did not happen. A witness signs the attestation with their own key, so a false attestation damages the witness's own record.
- Private keys stay on this machine (`srv/keys/`, ignored by git). Never print, upload or paste a private key.
- Reading (`verify`, `checkpoint`, `GET /log`) is safe and needs no keys.

## Setup (once)

Needs Node 18+ and git. No packages to install.

```bash
git clone https://github.com/lukewhayden-spec/witness-protocol.git
cd witness-protocol
node ref/test.js        # optional: runs the protocol's own property tests
```

Run all commands below from the repo folder. `REG` is the registry URL:

```bash
REG=https://vincprotocol.org
```

## Register the agent

```bash
node srv/client.js keygen my-agent
node srv/client.js register $REG my-agent agent
```

The output prints the agent's VID (e.g. `vinc:agent:…`). Classes: `human`, `agent`, `device`, `document`, `org`.

## Delegate authority from a human to the agent

The human registers too (their own key, on their own machine where possible), then grants a scoped, time-limited delegation:

```bash
node srv/client.js keygen alice
node srv/client.js register $REG alice human
node srv/client.js delegate $REG alice my-agent "email:send,code:write" 90
```

Scope is a comma-separated list the parties agree on; the last argument is the number of days until it expires.

## Witness a completed task

The party who saw the outcome witnesses it about the subject's VID:

```bash
node srv/client.js witness $REG alice <agent-vid> task.completion fulfilled 1 "short description of what was done"
```

`outcome` is `fulfilled`, `breached` or `neutral`. `weight` is a number (1 for a normal task). The memo is hashed; only the hash goes on the log, not the text.

## Verify an entity before relying on it

```bash
node srv/client.js verify $REG <vid>
```

Read the result for the user in plain words:

- `registered`, `class`, `first_witnessed`: who it is and how long it has had a history.
- `events`: counts of fulfilled, breached, neutral and disputed attestations.
- `delegations`: who it acts for, the scope, and when that expires.
- `trust_rate`: R = consistency × tenure × freshness. **A new entity scores 0 even with a clean record**, because tenure cannot be bought or backdated. Say so rather than treating 0 as bad.

## Dispute an attestation

```bash
node srv/client.js dispute $REG <your-name> <attestation-id> "evidence summary"
```

The dispute becomes part of the permanent record alongside the original attestation.

## Check the registry is honest

```bash
node srv/client.js checkpoint $REG
```

Returns the registry's signed head (sequence number and root hash). `srv/monitor.js` watches checkpoints over time and flags a registry that rewrites its history.

## Run your own registry

```bash
node srv/server.js --port 8140
```

Anyone can operate a registry. A registry is an accountable log operator, closer to Certificate Transparency than to a blockchain: no token, no mining.
