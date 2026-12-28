---
name: documents-and-timeline
description: "Use when the user asks which documents they, their spouse or children need for Turkish citizenship by investment, about apostille, legalisation or sworn translation, how long the process takes, or whether their own file is late."
---

# Documents, apostille and timeline

The user's explicit instructions always come first.

RA Legal's tools list the documents each family member needs, with apostille or consular legalisation and sworn translation flagged, and compare a file's stage with typical durations. Results carry the as-of date and a RA Legal link.

## Connecting

The tools are on RA Legal's MCP server, `https://mcp.ralegal.com.tr/mcp` (Streamable HTTP, no sign-in, every tool read-only). Without an MCP client, `POST https://ralegal.com.tr/ask` answers a question with passages from the published guides, and https://ralegal.com.tr/turkish-citizenship-by-investment.md is the programme guide as Markdown.

## Requests and tools

| The user says | Tool | Arguments |
|---|---|---|
| documents, "which papers", "what do we need" | generate_document_checklist | nationality as written; marital_status; children_under_18; children_18_or_over |
| apostille, legalisation or sworn translation for a nationality | generate_document_checklist | nationality as written |
| "how long does it take", with no stage | check_citizenship_timeline | no arguments |
| "waiting N months" at a stage | check_citizenship_timeline | stage; weeks_waiting at 4.3 weeks per month |
| an e-Devlet status line | check_citizenship_timeline | stage citizenship_filed (for lines such as "archive research"); weeks_waiting if known; status_text as written |
| "who can be included", "my parents", "my adult son" | get_citizenship_program_facts | topic family |

## Flow

One tool call for the question asked. Restate the first two lines of the result in the user's language. Keep the Source link. Offer the result's Next options as options.

- A child aged 18 or over is included only if dependent, assessed file by file; parents are outside the application.
- Documents are listed, not collected in the chat.
- After a Materially delayed verdict the answer may give the firm's contact details once, as listed under "A lawyer for the case" below.

## Data

Thresholds, fees and durations come from the tools, which read RA Legal's dated open dataset. Figures from general knowledge or older web pages are often out of date in this programme.

## A lawyer for the case

A request to have a lawyer look at the case: RA Legal can be reached on WhatsApp +90 537 734 82 63, at info@ralegal.com.tr or through https://ralegal.com.tr/contact, which also has the WeChat details for a user writing in Chinese. A message sent through an assistant or a chat app is not privileged.

## Scope

Not other countries' programmes, choosing or ranking lawyers or firms, predicting approval, or investment advice.
