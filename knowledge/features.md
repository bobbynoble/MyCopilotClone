# Copilot Studio Feature Register

Maintained by `knowledge-refresh`. Status as of the date shown. Source: Microsoft Learn
*What's new* unless noted. Always re-check before you commit a client design to a feature.

| Feature | Status (as of 2026-12-21) | Since | Notes |
|---|---|---|---|
| Microsoft Copilot harness (new experience; earlier called the GitHub Copilot harness in our notes) | Production-ready preview (Jun 2026); upgrade-from-standard tool in preview (Oct 2026) | Jun 2026 | Enhanced orchestration runtime alongside the standard harness. Upgrade tool carries over instructions, tools and prompts, rebuilds topics as skills/workflows, gives a migration report |
| Skills (SKILL.md + scripts + assets) | Harness feature | Jun 2026 | Reusable, exportable; Python runtime with 50+ packages (Devaney, Aug 2026) |
| Memory | GA (rolling out; may still be preview in some regions) | Jun 2026 | Per-user persistent context |
| Work IQ | GA (Oct 2026); added by default to new Microsoft Copilot harness agents | Mar–Oct 2026 | Grounds agents in M365 mail, calendar, files and chats. Write operations on by default, subject to permissions |
| Connected agents (other agents) on the harness | Preview | Jun 2026 | Front-door agent pattern |
| Agent-to-agent (A2A) protocol | GA (connected agent); A2A agent as connected agent in preview | Apr–Oct 2026 | Connected agents can also be Foundry-hosted or Microsoft 365 Agents SDK agents |
| Workflow / MCP server as a tool (harness) | Preview | Jul 2026 | |
| Entra Agent ID auto-created for every agent | Mandatory | Jul 2026 | Can't opt out |
| Real-time voice agents | Preview (digital messaging) | Apr–Jul 2026 | |
| Usage-based billing in Copilot Credits | Live | Aug 2026 | Use the agent usage estimator |
| Microsoft Agent 365 governance | Live | Aug 2026 | |
| Azure SQL tables as knowledge | Live | Aug 2026 | |
| Fabric IQ / Foundry IQ grounding | Preview | Jun–Aug 2026 | |
| Image rendering / embedded URL control | Live | Aug 2026 | Admin-centre setting |
| Extract node (workflows) | Live | Sep 2026 | Devaney tutorial Oct 2026 |
| Copilot node (workflows) | Preview | Sep 2026 | Runs Copilot Chat / Cowork tasks, Researcher, Analyst |
| Model picker incl. experimental models | Live | Sep 2026 | |
| Content safety evaluation method | Live | Sep 2026 | |
| File attachments (Word / Excel / PowerPoint) | GA | Sep 2026 | |
| Dataverse tables as knowledge (+ unstructured columns preview) | Live / preview | Sep 2026 | |
| Agent evaluations + multi-turn tests | GA | Mar 2026 | REST API (preview) and connector for automation |
| Computer use | GA | May 2026 | Standalone computer use tools in preview |
| Async responses for agent flows (beyond 2 min) | Live | May 2026 | |
| Prompt node in agent flows | Live | May 2026 | |
| Condition groups | Live | Jun 2026 | |
| VS Code Copilot Studio extension | GA | Jan 2026 | |
| Human review / request information action | Preview → in use | Nov 2025 | Devaney tutorial Sep 2026 |
| Customer Conversation harness (speech and chat, contact-centre style) | GA | Oct 2026 (preview) / Nov 2026 (GA) | Built from Copilot Studio or the Microsoft Contact Center Intelligence portal; Copilot Credits billing |
| Task agents (Microsoft Copilot harness) | Live | Nov 2026 | Delegate focused research/analysis/review without a connected agent per job |
| Success criteria for inline agents in workflows | Preview | Nov 2026 | Pass rates tracked over time |
| Sharing controls for agents with embedded maker credentials | Live | Nov 2026 | Per environment; not retroactive |
| Apps built from natural language | GA | Nov 2026 | Follow admin data/sharing policies |
| MCP and A2A publication channels | Preview | Oct 2026 | Expose an agent as a remote MCP server / A2A agent, Entra ID auth |
| Copilot Studio MCP (authoring from VS Code, GitHub Copilot CLI) | Live | Oct 2026 | Create, test, deploy and monitor agents from MCP clients |
| Agent's own account (Entra ID, mailbox, Teams presence) | Preview | Oct 2026 | |
| Event/scheduled triggers for autonomous agents | Preview | Oct 2026 | |
| Marketplace-shared skills | Preview | Oct 2026 | Share skills with people or the org |
| OneDrive for Business knowledge (Purview labels) | Live | Oct 2026 | |
| Admin control of allowed knowledge source types | Live | Oct 2026 | Power Platform admin centre |
| Model default GPT-5.5 Chat (standard harness); Claude Opus 4.8 GA | Live | Oct 2026 | Old default retained up to 30 days after an upgrade |
| Privacy statement link on conversations | Preview | Oct 2026 | |
| WhatsApp via Azure Communication Services channel | New connections blocked from 23 Oct 2026 | Oct 2026 | Existing connections keep working |
| Agent hooks (workflow runs on events, e.g. before a tool call) | Not stated on Devaney's page; not yet in Learn *What's new* — verify status | Nov 2026 | Devaney 2026-11-09. Use for deterministic guardrails on tools |
| Microsoft 365 Agents Toolkit (declarative agents with MCP server or API actions) | Per Devaney; check Learn for status | Oct–Nov 2026 | Pro-code route in VS Code, outside Copilot Studio |

## Devaney build patterns (recent)
| Date | Pattern | Link |
|---|---|---|
| 2026-12-14 | Evaluations: CSV test set, "compare meaning" method, 70/100 pass mark, review every failing row | https://www.matthewdevaney.com/test-your-agent-with-evaluations-in-copilot-studio/ |
| 2026-11-29 | Agent 365: onboard a custom (non-Microsoft) agent, then govern via M365 admin, Entra, Purview, Defender | https://www.matthewdevaney.com/turn-shadow-agents-into-governed-coworkers-with-agent-365/ |
| 2026-11-22 | M365 Agents Toolkit: connect an MCP server (none / OAuth dynamic / OAuth static) to a declarative agent | https://www.matthewdevaney.com/m365-agents-toolkit-connect-mcp-server-to-declarative-agent/ |
| 2026-11-09 | Agent hooks: pre-tool-use workflow that allows or denies SharePoint tool calls | https://www.matthewdevaney.com/how-to-use-agent-hooks-in-copilot-studio/ |
| 2026-10-26 | M365 Agents Toolkit: custom API (OpenAPI + API key) as an agent action | https://www.matthewdevaney.com/m365-agents-toolkit-add-a-custom-api-to-an-agent/ |
| 2026-10-11 | Extract node: document fields into a SharePoint library | https://www.matthewdevaney.com/how-to-extract-data-from-pdfs-word-excel-in-copilot-studio/ |
| 2026-09-27 | Human review on AI decisions with an audit trail | https://www.matthewdevaney.com/copilot-studio-ask-for-human-review-on-ai-decisions/ |
| 2026-09-13 | Multi-agent workflows: narrow agents, parallel branches, deterministic rules | https://www.matthewdevaney.com/how-to-build-multi-agent-workflows-in-copilot-studio/ |
| 2026-08-30 | Send and receive SMS in Copilot Studio | https://www.matthewdevaney.com/how-to-send-and-receive-sms-text-messages-in-copilot-studio/ |
| 2026-08-16 | Agent skills: build, review, package as zip | https://www.matthewdevaney.com/how-to-create-agent-skills-in-copilot-studio/ |

Tutorial source files: https://github.com/matthewdevaney/Copilot-Studio-Tutorials (also covers
Dataverse and Azure SQL knowledge, fuzzy search in Dataverse, Word documents from templates,
replying to emails, publishing to the web with SSO, and multi-agent orchestration).

Other recent repos worth knowing: `copilot-studio-transcript-viewer` (Power Apps code app),
`powerapps-custom-functions`, `M365-Agent-Tutorials`, `maf-firstagent` (Microsoft Agent
Framework), `fastmcp-mcpapps-quickstart` and `M365-MCP-Apps-Dataverse-Calendar` (MCP Apps).
