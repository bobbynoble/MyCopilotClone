# Copilot Studio Feature Register

Maintained by `knowledge-refresh`. Status as of the date shown. Source: Microsoft Learn
*What's new* unless noted. Always re-check before you commit a client design to a feature.

| Feature | Status (as of 2026-12-14) | Since | Notes |
|---|---|---|---|
| New experience / Microsoft Copilot harness (formerly called GitHub Copilot harness) | Production-ready preview | Jun 2026 | Enhanced orchestration runtime alongside the standard harness; standard to Microsoft Copilot harness upgrade tool in preview (Oct 2026) |
| Skills (SKILL.md + scripts + assets) | Harness feature | Jun 2026 | Reusable, exportable; Python runtime with 50+ packages (Devaney, Aug 2026) |
| Memory | GA (rolling out) | Jun 2026 | Per-user persistent context; may be preview in some regions |
| Work IQ | GA | Mar–Oct 2026 | Added by default to new Microsoft Copilot harness agents; write operations on by default, so check permissions |
| Connected agents (other agents) on the harness | Preview | Jun 2026 | Front-door agent pattern |
| Agent-to-agent (A2A) protocol | GA | Apr 2026 | |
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
| Customer Conversation harness | Preview | Oct 2026 | Speech and chat agents with sub-agents and human escalation; Copilot Credits |
| Task agents | Live | Nov 2026 | Microsoft Copilot harness; delegated research/analysis/review |
| Success criteria for inline workflow agents | Preview | Nov 2026 | Pass rates over time |
| Sharing controls for embedded maker credentials | Live | Nov 2026 | Per environment; not retroactive |
| Apps built from natural language | GA | Nov 2026 | Follow admin data and sharing policies |
| Teams Phone Agent integration for voice agents | GA | Nov 2026 | |
| Copilot Studio MCP (use from VS Code / GitHub Copilot CLI) | Live | Oct 2026 | |
| MCP and A2A publication channels | Preview | Oct 2026 | Entra ID auth |
| Connected agents: Foundry, M365 Agents SDK (live), A2A (preview) | Mixed | Oct 2026 | |
| Agent's own account (Entra ID, mailbox, Teams) | Preview | Oct 2026 | |
| Event and schedule triggers for autonomous agents | Preview | Oct 2026 | |
| Marketplace-shared skills | Preview | Oct 2026 | |
| OneDrive for Business knowledge (+ Purview labels) | Live | Oct 2026 | |
| Admin control of allowed knowledge source types | Live | Oct 2026 | |
| Model default: GPT-5.5 Chat (standard harness); Claude Opus 4.8 GA; 30-day hold on retired default model | Live | Oct 2026 | |
| Privacy statement link | Preview | Oct 2026 | |
| WhatsApp via Azure Communication Services: no new connections | Retired for new agents | 23 Oct 2026 | Existing connections keep working |
| Agent hooks (workflow at conversation start / prompt / pre-tool) | Status unconfirmed | Nov 2026 | Devaney only; not in Learn's What's new |

## Devaney build patterns (recent)
| Date | Pattern | Link |
|---|---|---|
| 2026-12-14 | Evaluations: CSV test set, compare-meaning, 70/100 pass mark | https://www.matthewdevaney.com/test-your-agent-with-evaluations-in-copilot-studio/ |
| 2026-11-29 | Agent 365 governing agents from any platform (Ignite recap) | https://www.matthewdevaney.com/turn-shadow-agents-into-governed-coworkers-with-agent-365/ |
| 2026-11-22 | M365 Agents Toolkit: connect an MCP server to a declarative agent | https://www.matthewdevaney.com/m365-agents-toolkit-connect-mcp-server-to-declarative-agent/ |
| 2026-11-09 | Agent hooks as pre-tool guardrails | https://www.matthewdevaney.com/how-to-use-agent-hooks-in-copilot-studio/ |
| 2026-10-26 | M365 Agents Toolkit: custom API via OpenAPI | https://www.matthewdevaney.com/m365-agents-toolkit-add-a-custom-api-to-an-agent/ |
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
