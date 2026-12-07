# Bite Club remote MCP server

Bite Club compares US, UK and EU nutrition labels, prepared orders and regional offers. Connect an MCP client using Streamable HTTP at `https://firstruleofbiteclub.com/api/v1/mcp`. The service supports anonymous read-only discovery.

The seven tools find foods, find menu hacks, compare craving swaps, build mission stacks, compare products, audit a label and match eight quiz answers to a Bite Club Member Card. Audit arguments accept either a catalog product or text from a single serving column and a market code. Price fields ending in `_minor` are cents or pence. An absent price means no qualifying in-stock observation from the preceding 24 hours.

Verify physical labels and allergens. Consult a clinician or pharmacist about GLP-1 medications or GI symptoms. The service supplies nutritional comparisons and product discovery.

Run the official Inspector from a network with access to the live endpoint.

```sh
npx --yes @modelcontextprotocol/inspector --cli https://firstruleofbiteclub.com/api/v1/mcp --transport http --method tools/list
```

The registry manifest, REST API contract and domain verification instructions are included in this directory. The license covers the wrapper files. Individual brands retain their trademarks and rights in source material.
