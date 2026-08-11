# Running Agent Office inside AgentOS

Agent Office is embedded as-is inside the [AgentOS](https://github.com/governancemanners-coder/AgentOS)
umbrella shell, surfaced from its sidebar under **Apps → Agent Office**.
AgentOS hosts the Agent Office UI in an `<iframe>`; no changes to this repo are
required.

## How it is wired

Agent Office runs its normal two processes:

```bash
npm run dev
```

- **Server** (Colyseus/Express): `ws://localhost:3000` (its default `PORT`)
- **UI** (Vite): `http://localhost:5173`

AgentOS embeds the **UI** and points at it via its `NEXT_PUBLIC_AGENT_OFFICE_URL`
environment variable (default `http://localhost:5173`). AgentOS itself runs on
port **3010** in the dev suite specifically so it does not collide with the
Agent Office server on `:3000`.

To run the whole stitched suite (AgentOS + Agent Office + AionUI) with one
command, use AgentOS's `pnpm dev:suite` — see
[`docs/integration.md`](https://github.com/governancemanners-coder/AgentOS/blob/main/docs/integration.md)
in the AgentOS repo.

## Standalone use

The embedding changes nothing about how Agent Office runs on its own — `npm run
dev`, `docker-compose up`, and the CLI all behave exactly as before.
