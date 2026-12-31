# Imtidad Atlas · Website and email automation

[View the website](https://sprightly-swan-d804cf.netlify.app/) · [Explore the workflows](#two-n8n-workflows) · [View the forms](#website-gallery)

I built a responsive French-language website for Imtidad Atlas, a construction and infrastructure company. My goal was to keep general messages separate from quote requests and let visitors know their request had been received.

**Project status** — This is a portfolio prototype. The website runs on Netlify and the workflows were built in a local n8n instance. Please browse without submitting personal information.

![Imtidad Atlas homepage with links to company activities, contact and quote requests](screenshots/home.webp)

## Two n8n workflows

A contact message and a quote request need different follow-up. I gave each form its own Google Sheets tab and n8n trigger. Both workflows use the same sequence of checks before sending an acknowledgment.

| Website form | Google Sheets tab | Workflow |
| --- | --- | --- |
| [General inquiry](screenshots/contact.webp) | `contact` | [View contact workflow](screenshots/n8n-contact.webp) |
| [Quote request](screenshots/quote.webp) | `demande devis` | [View quote workflow](screenshots/n8n-quote.webp) |

I used **HTML, CSS and JavaScript** for the interface. **Google Apps Script** writes each submission to the appropriate tab. A new row starts the corresponding **n8n** workflow.

![Contact workflow in n8n showing a new-row trigger, field preparation, two conditional branches, Gmail and row updates](screenshots/n8n-contact.webp)

<details>
<summary>View the quote request workflow</summary>

![Quote workflow with its own Google Sheets trigger and email branch](screenshots/n8n-quote.webp)

</details>

### How each row is processed

```mermaid
flowchart TD
    A["New row in Google Sheets"] --> B["Prepare fields in n8n"]
    B --> C{"Send acknowledgment?"}
    C -->|Yes| D["Send email through Gmail"]
    D --> E["Update the row in Google Sheets"]
    C -->|No| F{"Second condition"}
    F -->|True| G["Stop"]
    F -->|False| H["Update row without sending"]
```

The email acknowledges receipt and tells the visitor that the request is under review. The contact sheet records the result in the **Statut** column. This makes it possible to see which inquiries have already received a reply.

**Example contact record** · Fictional data

| Nom complet | Email | Sujet | Message | Statut |
| --- | --- | --- | --- | --- |
| Client Démo | demo@example.com | Travaux routiers | Intervenez-vous dans la région d’Oujda ? | Email envoyé |

### A reliability question

What if Gmail sends the email but the spreadsheet update fails? The row could still look unprocessed. Before a production rollout, I would test that case alongside two others — replaying the same row and receiving a new request from a returning contact. The goal is to avoid duplicate replies while preserving legitimate follow-up requests.

## Website gallery

| Contact | Request a quote |
| --- | --- |
| [![Contact page with a message form](screenshots/contact.webp)](screenshots/contact.webp) | [![Quote form with fields for the requester and company](screenshots/quote.webp)](screenshots/quote.webp) |

<table>
<tr><th width="72%">Business sectors</th><th>Mobile homepage</th></tr>
<tr>
<td><img src="screenshots/sectors.webp" alt="Public works, private sector construction and real estate development"></td>
<td><img src="screenshots/mobile.webp" alt="Mobile navigation menu and stacked contact buttons"></td>
</tr>
</table>

[**Youssef Rattaa**](https://github.com/youssef-rattaa) · Informatique Décisionnelle et Intelligence Artificielle (IDIA) · EST Oujda

This repository contains documentation and screenshots only. Source code, workflow exports, credentials and submission records are excluded.
