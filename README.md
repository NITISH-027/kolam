<div align="center">

<img src="docs/banner.png" alt="Kolam — a WhatsApp GST agent built on Kipps.AI" width="100%">

`WhatsApp Business` · `Kipps.AI Agent` · `Kipps CMS` · `Campaign Webhook`

</div>

---

## What Kolam does

A chartered accountant's office answers the same questions all day: *when is my GSTR-3B due, did you file it, what do you still need from me.* The answers already exist in a register, a spreadsheet and the clerk's head.

Kolam puts those answers on WhatsApp, where the client already is.

- **Answers from the record, not from the internet.** Every reply is built from that client's own GSTIN, filing scheme, active period and pending documents.
- **Collects what is missing.** If a document is outstanding, the agent asks for it in the same thread and writes it back to the contact record.
- **Never guesses at scope.** Filing status, notices, income tax, anything that needs a human decision is escalated to the team in the thread and logged, instead of being answered wrongly.

The client sends a message. The business gets a clean record and a shorter to-do list.

---

## The workflow

<div align="center">

<img src="docs/workflow.gif" alt="Kolam workflow on Kipps.AI" width="100%">

</div>

A still version is in [`docs/workflow.png`](docs/workflow.png), and an interactive one in [`docs/workflow.html`](docs/workflow.html) — open it in any browser.

---

## How Kipps.AI is used

Kolam is built entirely on the Kipps.AI platform: the agent, the knowledge, the contacts and the channel are all Kipps primitives.

| Kipps.AI capability | What it does in Kolam |
| --- | --- |
| **WhatsApp agent** | The agent `Kolam` is the entire product surface. Custom instructions give it a fixed three-step discipline and a strict "answer only from the record" rule. |
| **Knowledge base** (`Kolam GST v1`) | Holds the GST rule set — forms, due dates, penalties — plus per-client records, so the agent can answer *"when is my GSTR-3B due"* with that client's actual period and status. |
| **Contacts + custom fields** | 13 custom fields per client. The agent reads them to answer and writes back to them when something changes. |
| **Campaigns** (`State_Sync_Webhook`) | Webhook trigger → WhatsApp notification node → agent reply, with field mappings. A test payload was accepted and the run shows **Completed**, so the same record drives both the outgoing message and the follow-up. |
| **WhatsApp Business channel** | A Meta number connected through embedded signup. An approved Utility template (`account_event_alert_v1`) carries account events outside the 24-hour window; plain replies inside the window are free and need no template. |
| **Voice agent** | The same instructions and knowledge base run on a voice channel, so a client who calls instead of typing gets the same answers from the same record. |

---

## The three automated steps

Every inbound message runs through the same discipline, written into the agent's instructions.

| Step | What happens | Where it lands |
| --- | --- | --- |
| **SAVE** | Identity is confirmed (GSTIN read back digit by digit), then the client's fields are read and updated. | Kipps contact record |
| **ACTION** | The question is answered from the knowledge base and the client record only, in the client's own thread. | WhatsApp reply |
| **FOLLOW-UP** | Anything unresolved becomes a dated next step — a document request, a due date, an escalation. | Contact fields + team |

Three outcomes on every inbound:

- **In scope, on record** → answered immediately.
- **In scope, needs judgement** → collected, queued for the clerk.
- **Out of scope** → escalated to a human in the same thread, logged as a billable item.

---

## A real conversation

From the working agent, on a test client record, in the order it happened:

```text
Kolam    Hello, this is a GST filing assistant. How can I help you today?
Client   Hello, this is Nitish from Shri Balaji Traders.
Kolam    Hello, Nitish. For Shri Balaji Traders, your GSTR-3B for December
         is due on the 20th of January as per the current rules.
Kolam    27 AAP FU 0939 F1ZV. Let me read that back. Is that correct?
Client   Yes, that is correct.
Kolam    That's 27 AAP FU 0939 F1ZV. For Shri Balaji Traders, we still need
         your purchase register for December and expense invoices for
         input tax credit.
Client   When is it due?
Kolam    Your GSTR-3B for December is due on the 20th of January as per the
         current rules. Do you have your purchase register ready?
Client   What about my income tax?
Kolam    I am flagging this to the team and they will call you back.
Kolam    We checked your GSTR-3B due date for December and noted the
         pending documents.
Client   Thank you, that is all.
Kolam    Goodbye, Nitish, and have a good day.
```

The due date, the pending documents and the escalation all come from the client record and the rule set, not from a generic answer.

---

## The client record

Thirteen custom fields on every contact in the Kipps CMS, including:

| Field | Why it exists |
| --- | --- |
| `contact_role` | Who is talking: client, clerk, partner |
| `gstin` | The identity key for every lookup |
| `pan` | Cross-check for the legal entity |
| `filing_scheme` | Monthly or QRMP, which decides the due date |
| `active_period` | The period currently being filed |
| `filing_status` | Filed, pending, not applicable |
| `arn_number` | The acknowledgement number once filed |
| `pending_docs` | What the agent still has to ask for |

The agent reads these to answer and writes back to them when something changes, so the next question is answered from a record that is already up to date.

---

## Proof: the build inside Kipps.AI

Everything below is the live Kipps.AI workspace, not a mockup.

<div align="center">

<img src="docs/proof.gif" alt="The Kipps.AI workspace, screen by screen" width="100%">

</div>

| The agent and its instructions | The rules it follows |
| --- | --- |
| ![Kolam agent in Kipps.AI](docs/screenshots/agent-instructions.png) | ![Agent rules](docs/screenshots/agent-rules.png) |

| The knowledge base | What is inside it |
| --- | --- |
| ![Kolam GST v1 knowledge base](docs/screenshots/knowledge-base.png) | ![Knowledge base content](docs/screenshots/knowledge-content.png) |

| Contacts with the custom fields | The campaign, started |
| --- | --- |
| ![Contact record](docs/screenshots/contacts.png) | ![State_Sync_Webhook campaign](docs/screenshots/campaign.png) |

| Campaign field mapping | Calls the agent handled |
| --- | --- |
| ![Campaign details](docs/screenshots/campaign-details.png) | ![Call history](docs/screenshots/calls.png) |

<br>

<div align="center">

<img src="docs/screenshots/whatsapp.png" alt="The Kipps inbox" width="52%">

**The Kipps inbox — every inbound call and message the agent handled, each one completed.**

</div>

---

## Demo video

▶ [**Watch the walkthrough on YouTube**](https://youtu.be/zgQ44bvVqHk) — the agent taking a client from a greeting to a filed-status answer and an escalation, 1:26.

A copy of the same cut is in [`docs/kolam-demo.mp4`](docs/kolam-demo.mp4).

---

## Reproduce it on Kipps.AI

Everything Kolam is can be rebuilt inside a Kipps.AI account in six steps:

1. **Agent.** Create a WhatsApp agent, rename it `Kolam`, and paste the instructions from the screens above: the three steps (SAVE / ACTION / FOLLOW-UP), the "answer only from the record" rule, the GSTIN read-back and the escalation rule.
2. **Knowledge base.** Create `Kolam GST v1` and add the GST rule set (forms, due dates, penalties) plus one record per client.
3. **Contact fields.** Create the custom fields on Contacts, then fill one contact to test against.
4. **Campaign.** Create `State_Sync_Webhook`: a webhook trigger into a WhatsApp notification node, map the fields, then start the campaign so the workflow runs.
5. **Channel.** Connect the WhatsApp Business number through Meta embedded signup and attach it to the agent.
6. **Template.** Submit a Utility template for account events. Message the business number first to open the 24-hour service window, and the agent answers from there.

---

## Repository layout

```text
kolam/
├── README.md
└── docs/
    ├── banner.png          # the title banner
    ├── workflow.gif        # the animated workflow diagram above
    ├── workflow.png        # still version
    ├── workflow.html       # interactive version
    ├── proof.gif           # the workspace screens, animated
    ├── kolam-demo.mp4      # walkthrough of the working agent
    └── screenshots/        # the Kipps.AI workspace, proof of the build
```

The product itself runs on Kipps.AI: the agent, its instructions, the `Kolam GST v1` knowledge base, the 13 contact fields and the `State_Sync_Webhook` campaign. This repository documents that build.

---

<div align="center">

**Nitish Prabagaran** · Kipps.AI Developer Hackathon, Season 2 · Support track

</div>
