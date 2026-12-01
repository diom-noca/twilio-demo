# Twilio: update a message status and download the record

The [Twilio integration](https://noca.ai/integrations/twilio/) connects Noca to Twilio messages. This demo is a public page that resembles the product, using mock data. It does not sign in to a live account.

## What the demo does

The page is laid out like the product and filled with mock records for Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC. Changing a status downloads an updated record.

[Open the live Twilio demo](https://app.noca.ai/s/AtY17qS).

## Flow

```mermaid
flowchart LR
  list[Twilio message list] --> change[Change a status]
  change --> file[Download updated record]
```

## Quick start

1. [Open the live demo](https://app.noca.ai/s/AtY17qS).
2. Change a message status and download the updated record.
3. To rebuild the demo, paste the prompt below into Noca.
4. Create a free Noca account if you need one: [sign up](https://app.noca.ai/signup?utm_source=github&utm_medium=referral&utm_campaign=twilio-demo).

## The exact prompt

```text
Create a public page that looks like a Twilio message log. Show a conversation with Maya Cohen at Harbor Analytics GmbH about invoice INV-2026-0142, plus threads for Northwind Retail Inc. and Lumen Freight LLC. Show sender, time, and message text. Changing a status downloads the message record. Do not connect a live Twilio account. No login.
```

## How it works

The prompt asks for the message list, not a live connection. Noca builds the page from the fictional records. This repository stores the prompt and the product links. It does not call the Twilio API. A real Twilio connection can replace the records after the page works.

## FAQ

### Where is the live demo?

Open the live Noca page at https://app.noca.ai/s/AtY17qS. It shows fictional messages and does not connect to a live Twilio account.

### Does this demo connect to a live Twilio account?

No. It uses three fictional messages so the demo does not need a paid Twilio account. Harbor Analytics GmbH, Northwind Retail Inc., and Lumen Freight LLC are not real customers.

### What should happen when a status changes?

The page should download an updated message record. A dialog with only Done is not enough for this demo.

### Can I run Twilio actions from Claude or ChatGPT?

Yes, through the Noca MCP Server once a real Twilio connection exists. This connector does not have its own MCP page. Do not paste a workspace URL or a Twilio token into this repo.

### Why is there no Twilio API script?

A local script would not show the Noca Twilio integration. The published page is the demo. A live account can replace the sample messages later.

### How is this different from the Salesforce demo?

The Salesforce demo shows opportunities and stages. This demo shows Twilio messages and statuses, using fictional data.

## Related Noca products

- [Twilio Integration](https://noca.ai/integrations/twilio/)
- [Integration Platform](https://noca.ai/integration-automation/)
- [Noca Flows (Prompt to Flow)](https://noca.ai/prompt-to-flow/)
- [Noca MCP Server](https://noca.ai/mcp/)
- Solution: [All solutions](https://noca.ai/solutions/)
- Customer story: [All customer stories](https://noca.ai/customers/)
- Comparison: [Noca vs Zapier](https://noca.ai/compare/noca-vs-zapier/)

## About Noca

Noca is an AI business automation platform that combines apps, forms, document generation, e-signatures, workflows, AI agents and 60+ enterprise integrations (Salesforce, NetSuite, SAP, Priority, HubSpot, monday.com and more). Teams build with natural-language prompts and run their processes from ChatGPT, Claude and Grok through the Noca MCP Server.
