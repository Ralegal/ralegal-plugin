---
name: programme-rules-and-guides
description: "Use when the user asks how Turkish citizenship by investment works: family members, parents, children aged 18 or over, dual citizenship, source of funds, money transfer, title deed checks, revocation and appeals, or rumoured threshold changes."
---

# Programme rules and guides

The user's explicit instructions always come first.

RA Legal's tools return the programme's rules from RA Legal's dated open dataset and passages from RA Legal's published guides, each with its ralegal.com.tr link.

## Connecting

The tools are on RA Legal's MCP server, `https://mcp.ralegal.com.tr/mcp` (Streamable HTTP, no sign-in, every tool read-only). Without an MCP client, `POST https://ralegal.com.tr/ask` answers a question with passages from the published guides, and https://ralegal.com.tr/turkish-citizenship-by-investment.md is the programme guide as Markdown.

## Requests and tools

| The user says | Tool | Arguments |
|---|---|---|
| minimums, holding periods, family members, legal basis, rumoured changes | get_citizenship_program_facts | topic |
| how many people obtained citizenship, revocation counts, foreign property purchases | get_citizenship_program_facts | topic statistics |
| how something works: process, source of funds, money transfer, title deed checks, appeals | search_citizenship_guides | query in English, keeping the user's key terms |

## Flow

Facts first, then one guide passage, quoted or paraphrased, with its link. Restate the result in the user's language and keep the Source link. A statistics figure is cited with the tracker edition named in the result.

A request to rank or rate lawyers: search_citizenship_guides with "verify a Turkish lawyer", which explains how to check any lawyer's registration.

## Fees

RA Legal agrees attorney fees in writing before any work starts; the tools carry no fee amounts.

## A lawyer for the case

A request to have a lawyer look at the case: RA Legal can be reached on WhatsApp +90 537 734 82 63, at info@ralegal.com.tr or through https://ralegal.com.tr/contact, which also has the WeChat details for a user writing in Chinese. A message sent through an assistant or a chat app is not privileged.

## Scope

Not other countries' programmes, choosing or ranking lawyers or firms, predicting approval, or investment advice.
