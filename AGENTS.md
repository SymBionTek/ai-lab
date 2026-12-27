# SymBionTek AI Lab

## When to use this

Find a simulation by research question, compare profit-sharing scenarios by country and sector, or check the assumptions behind a result. Use the published snapshot, cite the scenario and the methodology. Do not treat simulations as forecasts or individual recommendations.

## Read-only tools

POST JSON-RPC to https://symbiontek.com/mcp for list_experiments or country_scenario. Example arguments for country_scenario are {"iso":"DEU","isic":"C","scenario":"test"}. The compromise field is the employee share of additional positive surplus in percent. Compare test with slow before drawing conclusions.

Use https://symbiontek.com/docs/mcp for read_document with page methodik, index, pricing, auth, datenschutz or impressum. Both servers accept initialize, tools/list and tools/call. No account is needed.

POST {"query":{"text":"Monte Carlo"}} to https://symbiontek.com/ask for keyword search. Use public search terms only. Do not send personal data.

- [Methodik und Grenzen](https://symbiontek.com/methodik.md)
- [Ländervergleich](https://symbiontek.com/Laender-Vergleich.csv)
- [Kalibrierung](https://symbiontek.com/Kalibrierung.csv)
- [Datenquellen](https://symbiontek.com/Datenquellen.txt)
- [Modellkatalog](https://symbiontek.com/catalog.json)
- [Szenarien](https://symbiontek.com/scenarios.json)

[Download the plugin with both skills](https://symbiontek.com/symbiontek-ai-lab.zip)
