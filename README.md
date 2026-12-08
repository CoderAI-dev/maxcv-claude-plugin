# MaxCV for Claude

![MaxCV icon](./.claude-plugin/icon.png)

MaxCV tailors your CV to the job you want. Give Claude your CV and a job
posting: MaxCV shows which of the posting's requirement and duty phrases your
CV already covers and which it misses, and rewrites the CV in the posting's own
wording while keeping to the experience you actually have. A tailoring can also
return role-fit notes, interview preparation and a cover letter.

This plugin bundles two things:

- **The MaxCV connector.** It points Claude at the hosted MCP server
  `https://maxcv.ai/mcp`. No account or sign-in is needed.
- **The `tailor-cv` skill.** It helps Claude choose between a quick assessment
  and a full tailoring, read the scores correctly, handle input limits and
  errors, and keep every claim in the CV true to the original.

## Get started

Install the plugin and ask Claude something like:

- "Here is my CV and a job posting. How well do they match, and what is
  missing?"
- "Tailor my resume to this job without adding anything I haven't done."
- "Compare my CV with these three offers and tell me which fits best."

Paste the CV and the posting as text, or point Claude at a file or a job page.

## Tools

| Tool | What it does |
| --- | --- |
| `score_cv` | Assesses the CV against the posting: a coverage score with the matched and missing phrases. Generates no document. |
| `tailor_cv` | Returns a tailored CV with before/after scores, role-fit notes, interview preparation and, when available, a cover letter. |

Free use through the connector allows 10 assessments per hour and 2 tailorings
per day per network. Each text can be up to 20,000 characters. For more
tailorings, saved history and PDF or Word export, use the web app at
<https://maxcv.ai>: pay per use, no subscription.

Scores describe how much of the posting's wording the CV covers. They are not
an employer's ATS score or a probability of being hired.

## What this plugin runs and sends

- The plugin contains no executable code, hooks or scripts. It ships a
  manifest, an MCP server entry, one skill file, an icon and a license.
- It connects to one service, `https://maxcv.ai/mcp`, operated by Coder AI.
  Each tool call carries the CV text and the job posting text you provide.
  Results carry the assessment and the tailored documents.
- MaxCV masks contact details before its AI models process the CV, and it
  calls AI models on OpenRouter with zero-data-retention routing required. CVs sent through the
  connector are not saved in the MaxCV database; call metadata (IP address,
  tool, input lengths, outcome) is kept for up to 30 days. Your data is never
  used for training and never sold.
- The plugin stores no credentials; the connector needs none.

See the [privacy policy](https://maxcv.ai/privacy_policy) and
[terms of service](https://maxcv.ai/terms), and write to
`support@coderai.dev` for help.

## Install in Claude Code

```sh
claude plugin marketplace add CoderAI-dev/maxcv-claude-plugin
claude plugin install maxcv@maxcv
```

Inside a session the same steps are `/plugin marketplace add
CoderAI-dev/maxcv-claude-plugin` and `/plugin install maxcv@maxcv`. Start a new
session afterwards.

## License

MIT. See [LICENSE](./LICENSE).
