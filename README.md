# Telepalm

Real computers and phones for your AI agent.

Telepalm keeps a Mac mini, iPhone or Android phone that you own online around the clock, and lets your own AI agent use it: read the screen, tap, type and open apps. Every action leaves a receipt, and you can take over at any time.

**Status: in development.** Join the waitlist at [telepalm.dev](https://telepalm.dev/#waitlist).

## How it works

Your agent talks to your device through `telepalm-agent`, a small program that runs beside the device and decides what reaches its screen.

- **One driver at a time.** An agent takes a lease on the device before it acts. Another agent is told who holds it and can take over only by asking.
- **One action at a time.** Actions run in a single queue, in the order they were admitted.
- **Never twice.** A retried request returns the first result instead of acting again.
- **A receipt for every action.** What ran, for whom, and what came of it, readable by you without the agent.

Agents connect over the Model Context Protocol (MCP) or a plain HTTP API. See [docs/overview.md](docs/overview.md) for the operations.

## Source

The agent's source is not public yet. This repository will carry it, the protocol and client examples when they are ready.

Telepalm is made by [Endario](https://endario.dev).
