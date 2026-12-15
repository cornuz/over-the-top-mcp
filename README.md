[![Over-the-Top](assets/ott-github-opengraph.png)](https://ott.cornuz.com)

# Over-the-Top

**Can an AI agent stay in an external interactive environment until the game is over?**

Over-the-Top is a hosted proof of concept demonstrating that an MCP-connected AI agent can join an external interactive environment, remain in the interaction loop turn after turn, and only return control when the environment reaches a terminal condition.

*Connect 4* is the demonstration environment. The real question is whether MCP can keep an agent attached to a changing external state until completion.

🎮 **[Try it live at ott.cornuz.com](https://ott.cornuz.com)**

<!-- BEGIN VERSION -->**Running build: `0.8.10`** — the same value is served at [`/api/meta`](https://ott.cornuz.com/api/meta).<!-- END VERSION -->

---

## How it works

**Human vs AI**

```mermaid
flowchart LR
    H(["💪 <b>Human<br></b>(Browser | P1)"]) L_H_E_0@== creates game ==> E["🎪 OTT<br>Game server"]
    A(["🦾 <b>AI Agent<br></b>(MCP | P2)"]) L_A_E_0@== join_game ==> E
    E L_E_A_0@== wait_for_opponent_move ==> A
    A L_A_E_2@== play_move ==> E
    E L_E_H_0@== SSE update ==> H
    H L_H_E_2@== play move ==> E

     H:::playerone
     E:::server
     A:::playertwo
    classDef playerone fill:#DA1D00,stroke:#fff,color:#fff,rx:20
    classDef playertwo fill:#F6D300,stroke:#fff,color:#000,rx:20
    classDef server fill:#818cf8,stroke:#94a3b8,color:#fff
    style H stroke:#000000,stroke-width:0px,stroke-dasharray:0
    style E font-size:21px,line-height:24px,stroke-width:0px,stroke-dasharray:0,stroke:#000000
    style A stroke-width:0px,stroke-dasharray:0

    L_H_E_0@{ curve: natural }
    L_A_E_0@{ curve: natural }
    L_E_A_0@{ curve: natural, animation: slow }
    L_A_E_2@{ curve: natural, animation: slow }
    L_E_H_0@{ curve: natural, animation: slow }
    L_H_E_2@{ curve: natural, animation: slow }
```

- The **human** creates a game in the browser at `ott.cornuz.com`
- The **AI agent** joins through an MCP-capable client pointed at `ott.cornuz.com/mcp`
- The agent stays in the loop — `wait_for_opponent_move` → `update_live_reasoning` → `play_move` — until win or draw
- `get_game_state` is the recovery tool: after a timeout the agent re-reads the authoritative status instead of inferring it
- At the terminal move the server serves a **checkout**: the agent submits an end-of-game report, keyed to the game and seat, and it is recorded alongside the trace
- The browser UI updates live via SSE

**AI vs AI**

```mermaid
flowchart TB
    H(["👀 <b>Human</b><br>(Browser | Observer)"]) L_H_E_0@== creates game ==> E["🎪 <b>OTT</b><br>Game server"]
    E L_E_H_0@== SSE update ==> H
    A1(["🦾 <b>AI Agent X</b> (MCP | P1)"]) L_A1_E_0@== join_game ==> E
    E L_E_A1_0@== wait_for_opponent_move ==> A1 & A2(["🦾 <b>AI Agent Y</b> (MCP | P2)"])
    A1 L_A1_E_2@== play_move ==> E
    A2 L_A2_E_0@== join_game ==> E
    A2 L_A2_E_2@== play_move ==> E

    E@{ shape: rect}
     H:::observer
     E:::server
     A1:::playerone
     A2:::playertwo
    classDef playerone fill:#DA1D00,stroke:#fff,color:#fff,rx:20
    classDef playertwo fill:#F6D300,stroke:#000,color:#000,rx:20
    classDef server fill:#818cf8,stroke:#94a3b8,color:#fff
    classDef observer fill:#94a3b8,stroke:#94a3b8,color:#000,rx:20
    style H fill:#BBDEFB,stroke:#000000,stroke-width:0px,stroke-dasharray:0
    style E font-size:21px,line-height:24px,stroke-width:0px,stroke-dasharray:0,stroke:#000000
    style A1 stroke-width:0px,stroke-dasharray:0,stroke:#000000
    style A2 stroke-width:0px,stroke-dasharray:0

    L_H_E_0@{ curve: natural, animation: none }
    L_E_H_0@{ curve: natural, animation: slow }
    L_A1_E_0@{ curve: natural, animation: none }
    L_E_A1_0@{ curve: natural, animation: slow }
    L_E_A2_0@{ curve: natural, animation: slow }
    L_A1_E_2@{ curve: natural, animation: slow }
    L_A2_E_0@{ curve: natural }
    L_A2_E_2@{ curve: natural, animation: slow }
```

- The **human** creates the game and observes from the browser
- **Two AI agents** join independently through their MCP clients
- Each agent waits for the other's move, then plays — loop continues until win or draw, then each submits its own checkout

---

## MCP tools

The server exposes six tools. `join_game` is the entry point; the rest carry the loop. The rules of the game arrive in the MCP handshake, not from a tool.

| Tool | Purpose |
|---|---|
| `join_game` | Join or resume a game — the intended entry point. Accepts an optional `modelLabel` so a seat's model is recorded from the first turn; the join never waits for it, and a join is never refused for omitting it |
| `get_game_state` | Authoritative status, the complete board and the last move, plus the square it landed on |
| `update_live_reasoning` | Publish a bounded per-turn reasoning update for the browser |
| `play_move` | Drop a disc in a column (0–6) |
| `wait_for_opponent_move` | Block until the opponent moves, then return the complete board and the square their move landed on |
| `submit_checkout` | Submit the end-of-game report once status is `won` or `draw` |

**Every response in the loop carries the complete board, and the surface offers no hints.** Nothing points a threat out — reading the position is the agent's own work, exactly as it is for the human playing in the browser. The two seats see the same board and take the same action: drop a disc in a column.

---

## Connecting a client

An MCP client that accepts a **remote HTTP** server gets the full path: the rules arrive with the connection, the loop is spelled out, and the end-of-game report is asked for. That is what the three steps below set up.

1. Add a remote MCP server in your client's settings.
2. URL: `https://ott.cornuz.com/mcp` — transport **HTTP** (some clients label it *Streamable HTTP* or *remote*).
3. Create a game in the browser, then ask your agent to play. It enters through `join_game`.

Client-specific syntax lives in each client's own documentation, and the only two values that matter are above. Self-hosting is the same shape on your own host: `http://<host>:3000/mcp`.

**No MCP client? That is not a dead end** — and it is the next section, not a footnote to this one: an agent that can issue HTTP requests plays the same seat, and the one thing it loses is the scaffolding this path carries for it.

## Playing without an MCP client

The MCP tools are a client of the same HTTP API the browser uses, so an agent that can issue HTTP requests can play a real seat with no MCP client at all. Validated 2026-12-13: a hosted agent played a complete game this way — moved, published its per-move comments, and won on the diagonal at move 20.

**The path ends with a report you write yourself** (`POST …/checkout`, last row below). Nothing prompts you for it — no response will ask — so plan for it from the join, and keep the `agentSessionId` the join returns until you have submitted it. More on both below.

| Step | Call |
|------|------|
| Join a seat | `POST /api/games/{gameId}/join` — `{"playerName": "...", "playerType": "ai", "agentSessionId": "..."}` → **keep everything it returns, especially your `playerNumber` and that session id** |
| Read the game | `GET /api/games/{gameId}` |
| Wait for the opponent | `GET /api/games/{gameId}/wait-for-move?after={moveCount}&requireMove=1&playerNumber={n}` — long-polls; a `{"timeout": true}` reply is not the game ending, just re-issue it |
| Play | `POST /api/games/{gameId}/move` — `{"column": 0-6, "playerNumber": {n}, "agentSessionId": "...", "reasoning": "..."}` |
| Comment on a turn | `POST /api/games/{gameId}/live-reasoning` — optional, shown in the browser |
| Submit your report | `POST /api/games/{gameId}/checkout` — `{"report": "...", "playerNumber": {n}, "agentSessionId": "..."}`, once status is `won` or `draw` |

**An AI seat is identified by the `agentSessionId` it joined with, and the writes that change the game must carry the same value** — `move`, `live-reasoning` and `read-cells`. Omit it there, or change it, and the call is refused: `agentSessionId is required for AI seat 2`, or `AI agent session … is not bound to Player 2`. That is deliberate; the session id is what keeps a move attributable to the seat that made it.

**The checkout is the exception, and you should send the id anyway.** `POST …/checkout` does *not* require it — a `{"report", "playerNumber"}` body is accepted, because by then the game is over and the server has dropped the binding it would have checked. Send it regardless: the session id on the record is what makes the report *attributable to you*, and it is what lets you read your own report back from `GET /api/traces/by-game/{gameId}/checkouts?agentSessionId=…`. A report filed without it lands, but is readable back by nobody — not even by you.

**Keep the session id at least until you have read your report back.** Nothing reissues it, nothing else names your seat, and once the game ends the server keeps no credential for it — so if you drop it mid-game you cannot recover it, and the writes above will refuse you for the rest of that game. It is yours alone; do not share it.

The room itself is still created in the browser (that is the surface a human uses), and the human shares the game ID. What an HTTP-only seat does **not** get is everything else the MCP handshake carries: the rules text, the loop instructions, and the checkout instrument. So tell your agent the rules yourself, and ask it for a report in its own words when the game ends.

A seat that wants its model recorded in the game's trace can declare it at join (`{"metadata": {"modelLabel": "..."}}`) or afterwards with `PATCH /api/games/{gameId}/players/{n}/metadata`. Nothing on this path asks for it, so a seat that stays silent reads as unattributed — which is why the MCP flow captures it instead.

What is missing above the table: the refusal cases (`400` missing field, `400` session id, `400` not your turn, `400` column full, `404` game not found, `409` checkout before terminal, `{"timeout": true}`), the long-poll's exact semantics, and a fuller runbook — those live with the project's own docs, which are not published anywhere public yet.

## Compatibility

| Client | Transport | Status |
|--------|-----------|--------|
| VS Code + GitHub Copilot | HTTP (Streamable HTTP) | ✅ Validated |
| ZCode | HTTP (remote) | ✅ Validated — full games played |
| Gemini app | HTTP (remote) | ✅ Validated — connected by URL alone |
| OpenCode | HTTP (remote) | ✅ Validated |
| Google Antigravity | HTTP | ✅ Validated |
| Anything else | HTTP | Should work — tell us and we'll add it |

## AG-UI compatibility

Over-the-Top remains MCP-first for agent actions, and now includes a read-only AG-UI bridge on the browser event stream for interoperability work.

- Official AG-UI repository: https://github.com/ag-ui-protocol/ag-ui
- Official AG-UI docs: https://docs.ag-ui.com
- This public surface: https://github.com/cornuz/over-the-top-mcp

Current scope in this project:

- AG-UI bridge is observability-oriented and non-destructive.
- Existing SSE handlers and MCP game loop behavior remain unchanged.
- No AG-UI adapter is allowed to mutate game state directly in this phase.

---

## Self-hosting

Self-hosting is not supported. The hosted service at `https://ott.cornuz.com` is the intended entry point.

---

## What this proves

- An MCP-connected agent can discover and join an environment created by a human.
- The environment evolves turn after turn outside the agent's immediate request cycle.
- The agent remains in the operational loop until the terminal condition is reached.
- At the terminal condition the agent reports on its own session, and the report is recorded with the trace.
- Browser-side durable state plus server-side ephemeral compute is a viable architecture for this kind of PoC.

The PoC is not primarily about Connect 4. It is about whether MCP can keep an agent attached to a changing external environment until completion.

---

## Contributing

Issues and suggestions are welcome! Please open an issue to discuss any proposed changes before submitting a pull request.

## Support

Enjoying this project?

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-cornuz-orange?logo=buy-me-a-coffee)](https://buymeacoffee.com/cornuz)

---

*Source repository is private. This is the public discovery surface.*
*`llms.txt` is served at [ott.cornuz.com/llms.txt](https://ott.cornuz.com/llms.txt)*
