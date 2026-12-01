---
title: "How We Connected Claude Directly to a CRM \u2014 and What Changed for the Sales Team"
slug: claude-crm-mcp-case-study
author: "Rhett John Esteban"
date: ""
cover: "../images/claude-crm-mcp-case-study/cover.webp"
seoTitle: "How We Connected Claude to a CRM with MCP: A Case Study"
description: "How we connected Claude directly to a CRM using MCP, what it can read and update, and what changed for the sales team."
originalUrl: https://mdrev.ai/blog/claude-crm-mcp-case-study
---

Case Study

# How We Connected Claude Directly to a CRM — and What Changed for the Sales Team

A behind-the-scenes look at giving a healthcare sales team an AI assistant that can actually see their leads, calendars, and invoices — what we built, what surprised us, and what we would tell any business considering it.

  **By:**  Rhett John Esteban, AI Solutions Architect • **Reading Time:**  7 Mins • **Focus:**  Claude, MCP & Sales Operations

![A sales team member asks Claude a question and Claude answers using live CRM data](../images/claude-crm-mcp-case-study/cover.webp)

From clicking through records to asking a question: what changes when AI can see the CRM.

In our article [What Is MCP, and Why Should Business Owners Care?](https://mdrev.ai/blog/what-is-mcp-for-business) , we explained how the Model Context Protocol lets AI work inside your business systems instead of just talking about them. This is what that looks like in a real deployment.

The client is a fully remote U.S. healthcare company that serves customers across the country. Like many growing businesses, it had already done the hard part: its CRM held every lead, every text and email conversation, every appointment, and every invoice. The problem was getting useful answers out of all that data fast enough to act on them.

## The Problem: All the Data, None of the Time

#### Manual Lead Reviews

Finding out which new leads hadn't been answered meant clicking through contacts and reading conversations one by one.

#### Warm Leads Going Quiet

Interested prospects who asked about pricing but didn't book were easy to lose track of between busy days of consultations.

#### Scattered Follow-Ups

Open invoices, support questions, and appointment changes lived in different parts of the CRM, so things slipped.

The team didn't need another dashboard. They needed someone who could look through everything each morning and say, "Here's what needs your attention today." That's a perfect job for AI — as long as the AI can actually see the data.

## The Solution: Claude, Connected Through MCP

We connected Claude to the client's CRM using an MCP server — the standard "plug" that lets an AI app securely look up and work with records in another system. Then we installed and configured the connection on the computers of the people who would use it every day: the sales lead and the clinical team.

Access was set up through a dedicated, scoped access key, treated like a password, so the AI could only reach what the work required.

![Architecture: the sales team asks Claude, Claude reads and updates the CRM through MCP, and tags trigger the CRM's own automations for actions MCP can't reach](../images/claude-crm-mcp-case-study/image-2.webp)

How the system fits together, including the tag-based workaround for actions the connection can't reach directly.

## What the Team Does With It Every Day

Instead of a long list of features, we built the system around four daily routines. Each one is a plain-English request the team can make at any time:

   Routine 1

#### The inbound lead audit

"Show me every inbound lead from the last few days, sorted by most recent activity. Who hasn't had a reply?" Claude checks each conversation and returns a short list of people waiting on the team.

   Routine 2

#### Calendar and conversation review

"What's on the consultation calendar this week, and what happened in yesterday's conversations?" Claude summarizes upcoming appointments and recent activity so nothing is a surprise.

   Routine 3

#### Warm-lead tracking

"Which interested leads haven't booked yet?" Claude flags prospects who asked about pricing, insurance, or specific products, along with context the rep needs before calling.

   Routine 4

#### Invoice follow-ups

"Which invoices are still open, and who should we remind?" Claude lists them so the team can follow up before small balances become write-offs.

**The Shift:**  The team stopped *searching*  the CRM and started *asking*  it. The morning review went from clicking through screens to reading a short, prioritized list.

## A Real Example: Finding Leads Hidden in the Opt-Out List

One of the most valuable findings came from a question nobody had time to ask before.

After a bulk text campaign, a wave of contacts replied "STOP" and were automatically opted out of text messages — exactly as compliance rules require. We asked Claude to review everyone who had opted out. It found about 89 contacts, and **four of them were already marked as qualified leads.**

Those four people hadn't said "no" to the company. They had only said no to text messages. Claude flagged them for outreach through other channels, like email or a phone call, so qualified prospects weren't silently written off — while still fully respecting their opt-out.

No one would have found those four by scrolling through a list. It took seconds to find them by asking.

## What MCP Couldn't Do — and How We Worked Around It

Honest case studies include the limits. The CRM's MCP connection covered contacts, conversations, calendars, and invoices well, but some parts of the system weren't available through it, including forms, automation workflows, the product catalog, and the AI calling feature.

For example, the team wanted Claude to be able to start an AI phone call to a lead. The connection couldn't trigger that directly. So we used a simple, reliable pattern:

- **Claude adds a tag.**  Tagging contacts *is*  something the connection can do, so Claude applies a specific tag, like "AI call requested," to the right contact.
- **The CRM's own automation takes over.**  A workflow inside the CRM watches for that tag and starts the AI call — using the CRM's built-in tools, with all of its normal rules and logging.
- **Everything stays traceable.**  The tag leaves a clear record of what was requested, when, and for whom.

This "tag as a trigger" approach is one of the most useful patterns in AI integration. When the AI can't reach a feature directly, let it make a small, safe change that the system's own automations already know how to act on. For the remaining pieces, like editing forms, we used the CRM's regular interface or its direct API.

## Before and After

| Task | Before | After (Claude + MCP) |
| --- | --- | --- |
| **Daily lead review** | Clicking through contacts and reading each conversation. | One request returns a prioritized list of who needs a reply. |
| **Warm leads** | Tracked from memory and notes; easy to lose. | Flagged automatically with context for the call. |
| **Invoice follow-up** | Checked when someone remembered. | Part of the regular review, every time. |
| **One-off questions** | "Can someone pull a list of…?" took a report or a spreadsheet. | Asked in plain English and answered in seconds. |
| **Hidden opportunities** | Buried in lists no one had time to review. | Found by asking — like qualified leads in the opt-out list. |

## 5 Lessons for Any Business Connecting AI to Its CRM

- **Sort by recent activity, not by date created.**  An old contact who messaged yesterday is a hot lead. Our most reliable audits sorted by the latest message, not when the contact was added.
- **Teach the AI to tell people from automations.**  CRMs are full of automated texts and emails. The AI needs clear rules for spotting which messages a person actually wrote, or "last contacted" means nothing.
- **Turn good prompts into SOPs.**  When a request works well, write it down word for word. Everyone on the team should run the same audit the same way.
- **Know what the connection can't reach.**  Map out the gaps early and plan workarounds — like tag-triggered automations — instead of discovering them mid-project.
- **Keep humans on customer-facing actions.**  Let the AI find, sort, flag, and draft. Let people decide what gets sent.

## The Bottom Line

Connecting Claude to the CRM didn't replace anyone on the sales team. It gave them back the time they were spending searching, and it surfaced opportunities they didn't know they had.

The technology is ready. The difference between a demo and a real result is the work around it: choosing the right daily routines, setting safe permissions, planning for the gaps, and training the team to use it.

### Want AI That Can Actually See Your Business?

Let's map the daily routines where a CRM-connected AI assistant will save your team the most time — and build it with the right access, safeguards, and training.

 [Contact us for AI solutions](https://mdrev.ai/)
