---
description: Gmail-ready email (in Polish) combining KSeF invoices received in the previous month and issued by me in the current month
allowed-tools: mcp__Ksef-Mcp__ksef_authenticate, mcp__Ksef-Mcp__ksef_query_invoices, mcp__Ksef-Mcp__ksef_session_status
---

Fetch KSeF invoices — those issued **to me** (received) during the **previous calendar month**, and those issued **by me** (created) during the **current calendar month** — and produce a single ready-to-copy Gmail email **written in Polish**. (I always issue the previous period's invoices during the current month, so the created side uses the current month while the received side uses the previous month.)

Steps:
1. Compute two date ranges relative to today's date (YYYY-MM-DD):
   - **Received range** = previous calendar month, first day through last day.
   - **Created range** = current calendar month, first day through today.
2. Call `mcp__Ksef-Mcp__ksef_authenticate` first. If a session already exists (`mcp__Ksef-Mcp__ksef_session_status` returns active), skip re-auth.
3. Call `mcp__Ksef-Mcp__ksef_query_invoices` **twice**, with `dateType`: `Invoicing`:
   - Received: `subjectType`: `Subject2` (invoices issued TO me), using the **received range** (previous month).
   - Created: `subjectType`: `Subject1` (invoices issued BY me), using the **created range** (current month).
4. Produce a **ready-to-paste Gmail email whose entire body is in Polish**, publishing an Artifact whose body IS the email (no page chrome — just the message as it should appear in the compose window). All prose, headings, table column labels, totals labels and the sign-off must be in Polish:
   - A Polish subject line the user can copy (state it above the artifact), e.g. `Faktury KSeF — otrzymane {poprzedni miesiąc}, wystawione {bieżący miesiąc}`.
   - A Polish greeting (`Dzień dobry,`) and a one-sentence intro naming **both periods** (otrzymane = poprzedni miesiąc, wystawione = bieżący miesiąc) and the combined count.
   - **Two labelled HTML `<table>` sections**, each with borders and right-aligned amounts, each heading stating its own month in Polish:
     - **Faktury otrzymane (Subject2) — poprzedni miesiąc** — columns: `Nr faktury`, `Numer KSeF`, `Data wystawienia`, `NIP sprzedawcy`, `Sprzedawca`, `Brutto`, `Waluta`.
     - **Faktury wystawione przeze mnie (Subject1) — bieżący miesiąc** — columns: `Nr faktury`, `Numer KSeF`, `Data wystawienia`, `ID nabywcy`, `Nabywca`, `Brutto`, `Waluta`.
     Use inline-friendly styling so it survives paste into Gmail with formatting intact.
   - Per-section totals (`Suma` gross **per currency** + invoice count) and a combined grand total per currency (`Suma łączna`).
   - A Polish sign-off (e.g. `Pozdrawiam,` followed by the name).
   - If `hasMore` or `isTruncated` is true on either query, add a Polish line noting the list may be incomplete (`Uwaga: lista może być niekompletna.`).
   Then tell the user (your own message, outside the email) to open the artifact, select all, and Ctrl+C / Ctrl+V into Gmail.
