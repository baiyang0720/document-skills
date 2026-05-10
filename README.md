# Document Skills for Claude Code

Official document creation and editing skills from [Anthropic](https://github.com/anthropics/skills). Create and edit PDF, DOCX, PPTX, and XLSX files directly in Claude Code.

## Skills Included

| Skill | Purpose |
|-------|---------|
| `pdf` | Extract text/tables, fill forms, merge/split PDFs |
| `docx` | Create & edit Word docs with tracked changes and comments |
| `pptx` | Create PowerPoint presentations with charts and layouts |
| `xlsx` | Create Excel spreadsheets with formulas and charts |

## Installation

```bash
/plugin marketplace add anthropics/skills
/plugin install document-skills@anthropic-agent-skills
```

Or via npx:
```bash
npx skills add anthropics/skills
```

## Usage

Just ask Claude normally — it will detect which document skill to use:

- "Extract text from this PDF"
- "Create a Word document with these sections"
- "Build a PowerPoint from this data"
- "Make an Excel sheet with sales figures and charts"

## Learn More

- [Official Anthropic Skills Repository](https://github.com/anthropics/skills)
- [Agent Skills Documentation](https://docs.anthropic.com/en/docs/claude-code/skills)
