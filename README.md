# BA Copilot

An AI-assisted requirements-to-delivery tool for the product team, built on Claude Code. It turns BA conversations into structured requirement documents, generates epics, user stories, and test scenarios, and (optionally) analyses the codebase to assess build impact — all sized in t-shirt sizes for the Delivery Lead and Product Owner.

## How a BA uses it

1. Open Claude Code in this repo and **just start talking** about the problem or feature. No template knowledge needed.
2. Claude shapes the conversation into a draft Requirement Document and shows it back for confirmation.
3. On approval, the document is saved as a Word file in a new versioned folder under `artefacts/`.
4. As the requirement matures (or stakeholders change their minds), tell Claude what changed — it shows a before/after summary, and on approval saves a new version. Old versions are never touched.
5. When requirements are mature enough, Claude generates epics, user stories, and UAT/end-to-end test scenarios — each traced back to requirement IDs.
6. Connect a code repo at any time to unlock effort/reuse analysis and business–code alignment checks.

## The one rule everyone must respect

**IDs are permanent.** PS-, REQ-, AC-, Q-, EPIC-, US-, TS- identifiers are never deleted, reused, or renumbered. Dropped items are marked Dropped but stay visible. This is what makes change tracking and traceability work.

## Repo layout

```
ba-copilot/
├── CLAUDE.md                  # Claude's project instructions (the tool's brain)
├── README.md                  # This file
├── templates/
│   └── brd-template.md        # The requirement document template (plain-language)
├── artefacts/                 # Approved documents, versioned
│   └── <DOC-ID>/<version>_<date_time>/<DOC-ID>.docx
├── config/
│   └── platform.json          # Storage mode: local folders or Jira/Confluence/Linear
├── .mcp.json.example          # Copy to .mcp.json to enable Atlassian / Linear integration
└── .claude/
    └── skills/
        ├── senior-business-analyst/   # Lead skill: chat-to-BRD, IDs, approvals
        ├── backlog-generator/         # Epics & stories (INVEST, split/extend logic)
        ├── test-scenario-generator/   # UAT & E2E scenarios traced to approved ACs
        ├── build-impact-analyst/      # Repo review, reuse, collision, sizing input
        ├── artefact-manager/          # Versioned Word docs & change logs
        ├── platform-sync/             # Jira/Confluence/Linear connection & migration
        ├── requirements-challenger/   # Adversarial pre-build review (gaps, ambiguities)
        └── traceability-auditor/      # Health check of the full ID chain & coverage
```

## Output format & platforms

All approved artefacts are Microsoft Word (.docx) by default, saved in versioned local folders. **On first run, Claude asks whether you'd like to connect Jira/Confluence or Linear instead** — and you can switch at any time later by simply saying "connect to Jira" or "connect to Linear". When you do, Claude walks you through the connection (copy `.mcp.json.example` to `.mcp.json`, sign in via the platform's own login), shows a dry-run migration summary, and — on your approval — moves all existing documents online with their IDs intact. Local folders remain as a backup archive, and if the platform is ever unreachable, Claude saves locally and re-syncs later.

## Maturity levels (how deep the AI goes)

- **Early** — epic candidates and open questions only
- **Growing** — epics + draft stories, gaps flagged
- **Ready** — full stories, approved acceptance criteria, test scenarios, sizing input
