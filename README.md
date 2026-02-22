# AI IDE Governance Templates

Boilerplate rules, agents, and memory templates for AI-assisted IDEs (Cursor and other agent-style tools). Use these to follow best practices for context governance, consistent AI behavior, and project discovery so the AI never assumes missing context or invents dependencies.

## What's included

- **Context governance** – Policies and agents that monitor conversation quality, warn when context is large or ambiguous, and suggest resets.
- **Global behavior rules** – Prioritize accuracy and existing architecture; never invent dependencies; always consult memory before answering.
- **Memory profiles** – Placeholder files for project, architecture, governance, dev practices, and environment. Fill these (or use the discovery workflow) so the AI has stable project context.
- **Discovery workflow** – Questionnaire and onboarding steps so the AI can learn your project once and persist answers into memory.

## How to use

1. **Copy into your project**
   - Copy the `.agent` and/or `.cursor` folder into your project root.
   - Use `.cursor` for Cursor IDE; use `.agent` for other tools that follow the same convention.

2. **Fill memory (or run discovery)**
   - Edit the files in `.agent/memory/` and `.cursor/memory/` with your project details, or
   - Use the discovery agent and questionnaire (see `discovery/`) so the AI asks you once and writes the memory files.

3. **Customize rules**
   - Adjust `rules/context_guardian.md` and `rules/global_governance.md` for your team’s policies.
   - Add or change agents in `agents/` as needed.

## Structure

```
.agent/   (or .cursor/)
├── agents/           # Agent definitions (e.g. context guardian)
├── rules/            # Global and context governance policies
├── memory/           # Project knowledge (fill or generate via discovery)
│   ├── project_profile.md
│   ├── architecture_profile.md
│   ├── governance_profile.md
│   ├── dev_practices_profile.md
│   └── environment_profile.md
└── discovery/        # Onboarding and questionnaire
    ├── discovery_agent.md
    ├── onboarding_workflow.md
    └── questionnaire_template.md
```

- **Rules** are read by the IDE to steer AI behavior.
- **Memory** is the source of truth the AI should consult before answering.
- **Discovery** describes how to populate memory (questionnaire + interactive onboarding).

## Compatibility

- **Cursor** – Copy `.cursor` into your repo; Cursor uses `.cursor/rules` and related conventions.
- **Other IDEs** – Copy `.agent` (or both). Adapt paths if your tool uses different folder names (e.g. `.agent` vs `.cursor`).

## Publishing this template

1. Create a new GitHub repository (e.g. `ai-ide-governance-templates`).
2. In the template folder, run:
   ```bash
   cd ai-ide-governance-templates
   git init
   git add .
   git commit -m "Initial template: rules, agents, memory, discovery"
   git remote add origin https://github.com/YOUR_USER/ai-ide-governance-templates.git
   git branch -M main
   git push -u origin main
   ```
3. In GitHub repo **Settings**, enable **Template repository** so others can use "Use this template".
4. Add topics: `cursor`, `ai`, `ide`, `templates`, `governance`, `developer-tools`.

## License

MIT – see [LICENSE](LICENSE).
