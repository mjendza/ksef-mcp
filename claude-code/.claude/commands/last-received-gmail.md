---
description: Gmail-ready email of KSeF invoices received (issued TO me) during the previous calendar month
allowed-tools: mcp__Ksef-Mcp__ksef_authenticate, mcp__Ksef-Mcp__ksef_query_invoices, mcp__Ksef-Mcp__ksef_session_status
---

Fetch all KSeF invoices that were issued **to me** (received) during the **previous calendar month** and produce a ready-to-copy Gmail email.

Steps:
1. Compute the previous calendar month relative to today's date. Date range is the first day through the last day of that month (YYYY-MM-DD).
2. Call `mcp__Ksef-Mcp__ksef_authenticate` first. If a session already exists (`mcp__Ksef-Mcp__ksef_session_status` returns active), skip re-auth.
3. Call `mcp__Ksef-Mcp__ksef_query_invoices` with:
   - `subjectType`: `Subject2` (invoices issued TO me)
   - `dateFrom`: first day of previous month
   - `dateTo`: last day of previous month
   - `dateType`: `Invoicing`
4. Produce a **ready-to-paste Gmail email**, publishing an Artifact whose body IS the email (no page chrome — just the message as it should appear in the compose window):
   - A subject line the user can copy (state it above the artifact).
   - A short greeting and one-sentence intro naming the period and count.
   - An HTML `<table>` with borders and right-aligned amounts, columns: invoice number, KSeF number, invoicing date, seller NIP, seller name, gross amount, currency. Use inline-friendly styling so it survives paste into Gmail with formatting intact.
   - A totals block: gross total **per currency** and the invoice count.
   - A neutral sign-off.
   - If `hasMore` or `isTruncated` is true, add a line noting the list may be incomplete.
   Tell the user to open the artifact, select all, and Ctrl+C / Ctrl+V into Gmail.
