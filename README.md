# claude-skill-authoring

> **This repo is retired.** It bundled April 2026 copies of four skills that have since moved on. Install them from their own repos. In Claude Code, one command at a time:
>
> ```
> /plugin marketplace add wan-huiyan/publish-skill
> /plugin install publish-skill@wan-huiyan-publish-skill
> /plugin marketplace add wan-huiyan/skill-anonymizer
> /plugin install skill-anonymizer@wan-huiyan-skill-anonymizer
> ```

## Where each skill went

| Was bundled here | Now |
|---|---|
| publish-skill | [wan-huiyan/publish-skill](https://github.com/wan-huiyan/publish-skill) |
| skill-anonymizer | [wan-huiyan/skill-anonymizer](https://github.com/wan-huiyan/skill-anonymizer) |
| skill-sync | retired; its version checks and drift report are in publish-skill |
| skill-portfolio-audit | retired; its release check is in publish-skill |
| skill-trigger-eval-subprocess-blindness | a note in publish-skill, [trigger tests that report 0% recall](https://github.com/wan-huiyan/publish-skill/blob/main/plugins/publish-skill/references/trigger-tests.md) |

The four old copies are no longer in this marketplace. A copy you already installed stays on your machine until you uninstall it, for example `claude plugin uninstall publish-skill@wan-huiyan-skill-authoring`.

## What is still here

The trigger-test note, corrected:

```
/plugin marketplace add wan-huiyan/claude-skill-authoring
/plugin install skill-trigger-eval-subprocess-blindness@wan-huiyan-skill-authoring
```

## License

MIT
