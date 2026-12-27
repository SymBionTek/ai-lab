# SymBionTek AI Lab

Explore [23 interactive experiments](https://symbiontek.com/#experiment) and compare modeled outcomes across eight countries, six industry groups and five scenarios. The lab is maintained by Andreas O. Schwan. Its public tools are read-only and require no account.

## Explore a model

Open the [English model guides](https://symbiontek.com/docs/experiments/en/) or the [deutsche Modellübersicht](https://symbiontek.com/docs/experiments/de/). For example, [Control Room](https://symbiontek.com/docs/experiments/en/controls/) explains how to detect missing or duplicated records. Use `read_experiment` with `{"experiment":"controls","language":"en"}` to retrieve its assumptions and equations.

For consulting projects see [Andreas O. Schwan at Schwan Consulting](https://schwanconsulting.tech/en/andreas-o-schwan).

## Install the skills

```sh
npx skills add SymBionTek/ai-lab
```

- [lab-experiments](skills/lab-experiments/SKILL.md) helps choose an experiment and explains how to test assumptions. Try “Find an experiment about false alarms in transaction monitoring.”
- [lab-scenarios](skills/lab-scenarios/SKILL.md) compares profit-sharing scenarios. Try “How does the compromise share change between test and slow for German manufacturing?”

## Connect the tools

Use [mcp.json](mcp.json) in a compatible client, or register the following Streamable HTTP endpoints individually.

| Endpoint | Tools |
| --- | --- |
| https://symbiontek.com/mcp | list_experiments, read_experiment, country_scenario |
| https://symbiontek.com/docs/mcp | read_document |

Without MCP, use the [catalog](https://symbiontek.com/catalog.json), [scenario data](https://symbiontek.com/scenarios.json) and [methodology](https://symbiontek.com/methodik.md). These are simulations, not forecasts. Submit only public parameters.

[Agent instructions](AGENTS.md) · [Plugin package](https://symbiontek.com/symbiontek-ai-lab.zip) · [Privacy](https://symbiontek.com/datenschutz/) · [Contact](https://symbiontek.com/#contact)
