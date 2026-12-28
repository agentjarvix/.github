<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./jarvix-logo-dark.svg">
    <img src="./jarvix-logo-light.svg" alt="Jarvix" height="56">
  </picture>
</p>

### The agent runtime for conversations with people

Your app sends an objective. Jarvix talks to whoever it takes, on **WhatsApp, Telegram, Microsoft Teams, Slack and
Discord**, follows up, negotiates, asks for your OK before it commits, and returns the result to your webhook with
the evidence.

**[agentjarvix.com](https://agentjarvix.com/en/)** · [For devs](https://agentjarvix.com/en/developers/) ·
[Docs](https://agentjarvix.com/en/docs/) · [Capabilities](https://agentjarvix.com/en/capabilities/) ·
[Services](https://agentjarvix.com/en/services/) · [Português](https://agentjarvix.com/pt/) ·
[Español](https://agentjarvix.com/es/) · [LinkedIn](https://www.linkedin.com/company/agentjarvix/) ·
[contact@agentjarvix.com](mailto:contact@agentjarvix.com)

**[Get access →](https://agentjarvix.com/en/#acesso)** · Ideas, requests, bugs and Q&A:
**[agentjarvix/community](https://github.com/agentjarvix/community)**

For AI agents and coding agents: [llms.txt](https://agentjarvix.com/llms.txt) ·
[llms-full.txt](https://agentjarvix.com/llms-full.txt) · every page also has a Markdown version.

---

#### How you connect

| | |
|---|---|
| **REST API + webhooks** | Send an objective, get signed events back (`WORK_CLOSED`, with outcome and evidence). |
| **MCP** | Let your coding agent or AI app hand conversations to Jarvix as a tool. |
| **A2A** | Agent-to-agent: your agent delegates the human side of the job. |

Multi-tenant from day one: mandates, approvals, memory per person and group, one agent per app. Through the API, your
app manages its customers (tenants), their people and groups, and the work.

#### Hosted

No servers and no AI provider keys: the AI is included. You pay for what you use.

#### Open pieces

| Project | What it is | Status |
|---|---|---|
| **[Jarvix SDK](https://github.com/agentjarvix/jarvix-sdk)** | Contracts and types to integrate and to write capabilities. `npm i @agentjarvix/sdk` | Open source (Apache-2.0) |
| **[Jarvix Capabilities](https://github.com/agentjarvix/jarvix-capabilities)** | What the agent knows how to do: work with people (follow-up, negotiation, interview, human handover), understand the owner and their business, and act in the real world (computer, calls, email, calendar, payments). Each agent turns them on and off. Skills on steroids: instructions plus tools, triggers, limits, approval and typed results. | Open source (Apache-2.0) |
| **[Jarvix Services](https://github.com/agentjarvix/jarvix-services)** | Ready-made MCP services: cities, providers, reminders, finances. Work with any agent. | Open source (Apache-2.0) |
| **[Jarvix Docs](https://github.com/agentjarvix/community/tree/main/docs)** | The source of the public documentation, in the community repository. | Public |

The Jarvix Runtime itself is closed source and runs hosted. Want to build a capability or an MCP service? Open a pull request in
[jarvix-capabilities](https://github.com/agentjarvix/jarvix-capabilities) or
[jarvix-services](https://github.com/agentjarvix/jarvix-services), or write to
[contact@agentjarvix.com](mailto:contact@agentjarvix.com).

#### Built with Jarvix

- **[Jarvix Assistant](https://agentjarvix.com/en/assistant/)**: a personal assistant on WhatsApp that solves everyday
  problems, keeps reminders and tracks expenses. [Talk to it on WhatsApp](https://wa.me/554531978883).
- **[Keuron](https://keuron.ai)**: alerts one physician after another when a critical finding comes up, until someone
  takes it.
- **[Asaph](https://agentasaph.com)**: confirms on WhatsApp who's playing on Sunday and lets the others know.
- **Treinaldo**: sends membership reminders, confirms classes and answers people who want to
  train.
- **[Epeople](https://epeople.com.br)**: brings Jarvix to its healthcare products.
- **[Kavor](https://agentkavor.com)**: visual workspace for coding agents; through Jarvix, the agents talk to you on
  WhatsApp.

