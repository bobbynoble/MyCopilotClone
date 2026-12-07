# Copilot Studio Feature Register

Maintained by `knowledge-refresh`. Status as of the date shown. Source: Microsoft Learn
*What's new* unless noted. Always re-check before you commit a client design to a feature.

| Feature | Status (as of 2026-12-07) | Since | Notes |
|---|---|---|---|
| Microsoft Copilot harness (formerly noted here as the GitHub Copilot harness / new experience) | Learn now uses the name *Microsoft Copilot harness*; preview status of the harness itself not restated on What's new | Jun 2026 | Enhanced orchestration runtime alongside the standard harness. Check Learn for current status before committing. |
| Skills (SKILL.md + scripts + assets) | Harness feature | Jun 2026 | Reusable, exportable; Python runtime with 50+ packages (Devaney, Aug 2026) |
| Memory | GA (rolling out; may still be preview in some regions) | Nov 2026 | Per-user persistent context on the Microsoft Copilot harness |
| Work IQ | GA; added by default to new Microsoft Copilot harness agents, write operations on by default | Oct 2026 | Grounds agents in M365 mail, calendar, files and chats |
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
| Task agents (Microsoft Copilot harness) | Live | Nov 2026 | Delegate focused research/analysis/review without a connected agent per job |
| Success criteria for inline agents in workflows | Preview | Nov 2026 | Run results and pass rates over time |
| Sharing controls for agents with embedded maker credentials | Live | Nov 2026 | Per environment; not retroactive |
| Teams Phone Agent integration (voice) | GA | Nov 2026 | Customer Conversation or standard harness |
| Natural-language app creation | GA | Nov 2026 | Follows admin data and sharing policies |
| Customer Conversation harness (speech/chat, sub-agents, human escalation) | Preview | Oct 2026 | Copilot Credits billing |
| Admin control of allowed knowledge source types | Live | Oct 2026 | Local files, SharePoint/OneDrive, public websites |
| Model retention for up to 30 days after default upgrade | Live | Oct 2026 | Test and migrate before retirement |
| Copilot Studio MCP (use VS Code / GitHub Copilot CLI to build agents) | Live | Oct 2026 | |
| Upgrade standard-harness agent to Microsoft Copilot harness | Preview | Oct 2026 | Migration report; topics become skills or workflows |
| MCP and A2A channels (expose agent as MCP server / A2A agent) | Preview | Oct 2026 | Entra ID auth |
| OneDrive for Business knowledge | Live | Oct 2026 | Purview sensitivity labels supported |
| Marketplace-shared skills | Preview | Oct 2026 | Share by person or organisation |
| Agent with its own account (Entra ID, mailbox, Teams presence) | Preview | Oct 2026 | |
| Event/schedule triggers for autonomous agents | Preview | Oct 2026 | |
| Connected agents: Foundry, M365 Agents SDK; A2A | Live / A2A preview | Oct 2026 | |
| Default model GPT-5.5 Chat (standard harness); Claude Opus 4.8 GA; GPT-5.3 Chat preview | Live | Oct 2026 | |
| Privacy statement link at start of conversation | Preview | Oct 2026 | |
| WhatsApp via Azure Communication Services: no new connections from 23 Oct 2026 | Deprecation | Oct 2026 | Existing connections keep working |
| Agent hooks (pre-tool-use etc. run a workflow) | Not listed on What's new (verify on Learn) | Nov 2026 | Devaney tutorial 2026-11-09: pre-tool hook workflow allow-lists SharePoint lists |
| Agent evaluations + multi-turn tests (Devaney video 2026-12-06 covers graders: meaning match, keywords, custom) | GA | Mar 2026 | REST API (preview) and connector for automation |
| Computer use | GA | May 2026 | Standalone computer use tools in preview |
| Async responses for agent flows (beyond 2 min) | Live | May 2026 | |
| Prompt node in agent flows | Live | May 2026 | |
| Condition groups | Live | Jun 2026 | |
| VS Code Copilot Studio extension | GA | Jan 2026 | |
| Human review / request information action | Preview → in use | Nov 2025 | Devaney tutorial Sep 2026 |

## Devaney build patterns (recent)
| Date | Pattern | Link |
|---|---|---|
| 2026-12-06 | Automated evaluations (video; written post expected) | https://www.matthewdevaney.com/video-copilot-studio-evaluations-100-automated-agent-testing/ |
| 2026-11-29 | Agent 365: onboard a non-Microsoft (Python) agent for governance (Ignite talk video) | https://www.matthewdevaney.com/turn-shadow-agents-into-governed-coworkers-with-agent-365/ |
| 2026-11-22 | M365 Agents Toolkit: connect MCP server (no-auth and OAuth) to a declarative agent | https://www.matthewdevaney.com/m365-agents-toolkit-connect-mcp-server-to-declarative-agent/ |
| 2026-11-09 | Agent hooks: pre-tool workflow with allow-listed SharePoint list IDs | https://www.matthewdevaney.com/how-to-use-agent-hooks-in-copilot-studio/ |
| 2026-10-26 | M365 Agents Toolkit: add a custom API to a declarative agent (not read in detail) | https://www.matthewdevaney.com/m365-agents-toolkit-add-a-custom-api-to-an-agent/ |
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
