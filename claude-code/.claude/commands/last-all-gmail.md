---
description: Gmail-ready email combining KSeF invoices received in the previous month and issued by me in the current month
allowed-tools: mcp__Ksef-Mcp__ksef_authenticate, mcp__Ksef-Mcp__ksef_query_invoices, mcp__Ksef-Mcp__ksef_session_status
---

Fetch KSeF invoices — those issued **to me** (received) during the **previous calendar month**, and those issued **by me** (created) during the **current calendar month** — and produce a single ready-to-copy Gmail email. (I always issue the previous period's invoices during the current month, so the created side uses the current month while the received side uses the previous month.)

Steps:
1. Compute two date ranges relative to today's date (YYYY-MM-DD):
   - **Received range** = previous calendar month, first day through last day.
   - **Created range** = current calendar month, first day through today.
2. Call `mcp__Ksef-Mcp__ksef_authenticate` first. If a session already exists (`mcp__Ksef-Mcp__ksef_session_status` returns active), skip re-auth.
3. Call `mcp__Ksef-Mcp__ksef_query_invoices` **twice**, with `dateType`: `Invoicing`:
   - Received: `subjectType`: `Subject2` (invoices issued TO me), using the **received range** (previous month).
   - Created: `subjectType`: `Subject1` (invoices issued BY me), using the **created range** (current month).
4. Produce a **ready-to-paste Gmail email**, publishing an Artifact whose body IS the email (no page chrome — just the message as it should appear in the compose window):
   - A subject line the user can copy (state it above the artifact).
   - A short greeting and one-sentence intro naming **both periods** (received = previous month, issued = current month) and the combined count.
   - **Two labelled HTML `<table>` sections**, each with borders and right-aligned amounts, and each label stating its own month:
     - **Received (Subject2) — previous month** — columns: invoice number, KSeF number, invoicing date, seller NIP, seller name, gross amount, currency.
     - **Issued by me (Subject1) — current month** — columns: invoice number, KSeF number, invoicing date, buyer identifier, buyer name, gross amount, currency.
     Use inline-friendly styling so it survives paste into Gmail with formatting intact.
   - Per-section totals (gross **per currency** + invoice count) and a combined grand total per currency.
   - A neutral sign-off.
   - If `hasMore` or `isTruncated` is true on either query, add a line noting the list may be incomplete.
   Tell the user to open the artifact, select all, and Ctrl+C / Ctrl+V into Gmail.
