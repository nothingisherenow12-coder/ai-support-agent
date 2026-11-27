# Demo guide

## Hosted demo

The deployed frontend is available at [AI Support & Operations Agent](https://ai-support-agent-seven.vercel.app/). On 27 November 2026, I verified that the site loaded and displayed its workspace sign-in page. The backend health endpoint returned `status: ok` and `database: ok` at that time. The demo requires workspace credentials; this repository does not publish them. I did not sign in or access the internal workspace or its customer data during this check.

## Suggested 3-minute walkthrough

Use a demo workspace with synthetic data. Do not upload real customer or resume documents to a public demo.

1. Sign in with a demo account.
2. Open **Customers** and show search, customer details, and the linked ticket list.
3. Open **Tickets** and demonstrate filters and pagination.
4. Open **Knowledge Base**, upload a text-based sample PDF, and wait for indexing.
5. Ask a question answered by the PDF. Show the cited document and chunk. Ask for a fact absent from the PDF and show the insufficient-evidence response.
6. In **Assistant**, ask for customer tickets and show the structured result.
7. Ask the assistant to create a ticket. Show that it creates a proposal first; approve and execute it only in a disposable demo workspace.
8. Open **Actions** and **Team / Audit** to show proposal history, role management, and audit events where available to the account.

## Evidence and access

The hosted frontend and backend health check are reachable, but this check did not validate an authenticated end-to-end workflow because no demo credentials were provided. To make a public portfolio demo complete, configure a separate disposable workspace and publish either:

- screenshots of the customers, knowledge answer with citation, and action approval flow; or
- a short screen recording following the walkthrough above.

Use synthetic records and redact personal data, email addresses, API URLs containing tokens, and browser credential prompts before publishing evidence.

## Local demo

Follow the root README’s **Local development** instructions. Seed only the local database with the included synthetic demo data. Use this flow to capture screenshots or record a short video without exposing production customer data.
