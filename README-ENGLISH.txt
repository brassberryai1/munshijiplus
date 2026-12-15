MUNSHIJI 1.108

Read this one page. There is no other document to read.

Munshiji shows your Tally books on this PC and on your phone.

THIS BUILD ONLY READS FROM TALLY. It does not create vouchers in Tally. Voucher writing is not in this build yet, so there is no switch for it and nothing to turn on. Every figure you see comes from what Tally already has.

Even so, back up this company in Tally before you start, the way you would before any new tool reads your books. It costs a minute and it is the one thing that cannot be undone.

WHAT IS NEW IN 1.108

- Accounts, done by Indian accounting rules. A new set of reports under Reports in the left menu: Balance Sheet (Schedule III heads), Trading and Profit & Loss, Trial Balance with every group and sub-group, Sundry Debtors and Sundry Creditors with bill-wise ageing (0-30, 31-60, 61-90, 91-180, 180+ days), any Ledger with running balance, Cash and Bank book, Cash Flow, Loans (taken and given), Sales and Purchase analysis (by month, party, item, city), Broker / Salesman with kgs and brokerage, GST summary, Expenses, Month by month, Ratios, and Checks & Setup.
- Every report can be printed or saved as PDF (PDF / Print button) and downloaded for Excel (CSV button). Pick any From and To date.
- Heads now follow the whole group chain in Tally. A ledger under your own group (for example "Debtors - Ahmedabad" under Sundry Debtors) is a Sundry Debtor. Before, only the ledger's direct group was looked at, so such ledgers were missed or put in the wrong place.
- Receipts and Payments are now decided by the ledger lines, not the voucher type name: a receipt is any voucher where cash or bank is debited, a payment is any voucher where cash or bank is credited. The party is the other side, and each one is labelled: from customers, loan taken, capital, refund, expenses, taxes paid, and so on. Contra (cash to bank) is shown on its own.
- Dr and Cr were read backwards in places. In Tally's XML a debit is a negative number; that is now the rule everywhere, so debtors no longer show up as creditors.
- Item invoices: the Sales / Purchase ledger sits inside the item line in Tally (accounting allocation). It is now read, so Sales Accounts and the voucher's credit side are complete.
- Bill-wise details (New Ref, Agst Ref, Advance, On Account) and credit days are read from each voucher, so outstanding is bill by bill. Where a party has no bill-wise details, the oldest bill is treated as paid first.
- Cancelled and optional vouchers are left out of every total, as in Tally.
- Your TDL fields: broker from VCHSalesmanName, brokerage from TDLFREIGHT or the Dalali ledger, nett kgs from VMETERTOTAL, city from the ledger's city field. UDF names no longer carry a stray " DESC" at the end, so these are found.
- Closing stock comes from Tally's Stock Summary; if Tally does not send it, type it once in Checks & Setup.
- If your Tally does not send the group list, Checks & Setup lists the groups without a head; choose the Tally group once and it is remembered. There is also a switch to read groups and closing balances with a small read-only report.
- After updating, press Full Sync once so the saved vouchers are read again with the new rules.

WHAT IS NEW IN 1.107

- Brokerage: the broker's name is now looked for in five places, in this order: the Broker Name field, the SalesmanName field (and Salesman, Salesman Name, SVCHSalesmanName, Dalal), the broker's own ledger line on the voucher, the Dalali ledger's own name (for example "Dalali - Ramdev" gives Ramdev), and the narration when a word in it matches a ledger in Tally exactly. Every row and the detail pane say which of these gave the name. If none of them names a broker, the voucher stays in its own group and the screen says so.
- Receipts and Payments: the voucher type is matched by name, not only by one spelling, so Receipt, Receipts, Receipt Vch, Receipt Voucher and Rcpt all count, and so do Payment and Pmt. Receipt Note, Delivery Note and Goods Receipt Note are still left out, because they do not move money.
- When Receipts or Payments is empty, the screen now prints a census: how many vouchers came in the sync, how many of each voucher type, and how many were left out and why. That answers whether the book is truly empty or the vouchers are sitting under a type name Munshiji did not recognise.
- Detail tables in the right-hand pane: the amount column no longer sits against the edge, so the numbers have room.

WHAT IS NEW IN 1.106

- Brokerage: the broker's name is now read from the voucher's SalesmanName field as well, and from Salesman, Salesman Name, SVCHSalesmanName and Dalal. If a voucher carries Broker Name, that is used first; SalesmanName is the fallback.
- If the name in that field is also a ledger in Tally, the ledger's own spelling is shown, so the name matches your books.
- The broker's detail pane says which field the name came from, for example "name from the voucher's SALESMANNAME field".
- Where a voucher has a Dalali line and no name in any of those fields, that voucher still sits in its own group, and the pane now lists the fields that did come with those vouchers, so the missing field is visible instead of guessed.
- The Brokerage block no longer appears on Receipts or Payments. It was left over from the Brokerage screen when you moved to another book; every book now starts clean, and the right-hand pane no longer keeps the previous screen's content.
- Receipts and Payments: every row now shows the party, the amount, and the dates of the vouchers behind it.

WHAT IS NEW IN 1.105

- Every head now comes from Tally's own ledger groups - the group each ledger sits under in Tally. Nothing is worked out from the ledger's name. If the sync has not sent a ledger's group, that ledger is left out and the screen says so; it is never guessed into a head.
- Outstanding now holds only sundry debtors and sundry creditors. A bank ledger, a cash ledger, or any other head is not in this list at all. The line under the list says how many ledgers were left out and names them, so you can see that Kotak Mahindra Bank or Cash is missing because it is a bank or cash account, not a party.
- Which half a party sits in now follows its head in Tally, not the Dr/Cr sign. A creditor you paid in advance stays in "Payment to be paid"; a debtor who has paid you in advance stays in "Payment to be received".
- Receipts now shows only those receipts whose party is a sundry debtor in Tally - the party whose payment has come in. Payments shows only those payments whose party is a sundry creditor - the party we have paid. A receipt or payment against a bank or cash ledger is not in either list; the line under the list says how many were left out and names them.
- Parties screen: under each name it now shows the ledger's group from Tally, so a bank or an expense ledger is not mistaken for a party.
- Cash and Bank books find their ledgers from Tally's groups too, not from the word "cash" or "bank" in a name.

WHAT IS NEW IN 1.104

- Bill wise now reads as a bill record, not a number with a caption. Every bill-wise list - Sales, Purchases, and the party drill-down inside Outstanding - shows the same labelled fields in the same order: Bill no, Date, Party, Amount, Still open. In the Outstanding drill-down there is also Days, as before. The party is shown in the drill-down too, even though that list is already one party.
- The totals row stays under the drill-down, and the line "every figure here is added up from the vouchers in this period, nothing else" stays under the Sales and Purchases lists.
- The columns keep their labels in a narrow window as well; on a phone the phone page is the place to look, as before.

WHAT IS NEW IN 1.103

- Receipts and Payments now say which way the money goes. The Receipts screen is headed "Receipts: money received" and the line under it says these are the parties whose payment has come in, against bills you raised - money coming in to you. The Payments screen is headed "Payments: money paid out" and says these are the parties we have paid, against bills they raised - money going out from you.
- Outstanding has two parts inside it: "Payment to be received" (what these parties owe you) and "Payment to be paid" (what you owe them). Each part has its own list, its own total and its own drill-down. A button on the Receipts screen takes you straight to the "to be received" half, and one on Payments takes you to the "to be paid" half.
- Bill wise. The drill-down on Outstanding now shows, for each party: bill number, date, bill amount, how much of it is still open, and how many days old it is, with a totals row that adds up to the party's figure. Sales and Purchases also have a third view, "Bill wise", showing every bill with its date, party, amount and how much is still open.
- Brokerage: where a voucher carries a Dalali line but no broker on the voucher itself, the row now says "no broker on this voucher" instead of leaving the name blank, and the note under it says which field the broker is read from.

WHAT IS NEW IN 1.102

- The GSTR-1 card now covers the whole return, not only the B2B invoices. Under the invoice list there are two more tables from the same file:
  - B2C summary, rate by rate: what the return says at each GST rate against the B2C sales in your books for that month. The books' side is every sale that was not matched to a B2B invoice in the return, grouped by the rate worked out from the invoice's own tax lines; a sale with no GST line sits in its own row called "rate not in the books" rather than being counted as zero.
  - HSN summary: what the return says for each HSN against the HSN written on your own invoices, with the number of invoices and the net weight. An invoice with no HSN filled in is shown as such and never counted as zero.
- The download button now gives one CSV with all three sections in it (B2B, B2C, HSN), each row carrying its status and the reason.

WHAT IS NEW IN 1.101

- GSTR-1 reconciliation, B2B invoices. On the Sync Process page there is a card: choose the GSTR-1 JSON you downloaded from the GST portal for one month, press Compare, and every B2B invoice in that return is put next to the sale in your books. It shows what matches, what differs in total, what differs in tax, what is in your books but not in the return, and what is in the return but not in your books, with a line saying what is different. A button downloads the whole list as a CSV.
- What it does not do yet: the B2C summary and the HSN summary of the same return. Those come in the next build, on the same card.
- Two limits, said plainly. The GSTIN in that table comes from the filed return, because the synced books do not carry a party's GSTIN - the app never fills one in by itself. And the tax in your books is added up from the GST ledger lines on the invoice (CGST, SGST/UTGST, IGST, Cess); where an invoice has no such line the row says the tax is not in the books instead of showing a zero.
- Nothing in this card writes into Tally, and the file you choose stays on this PC.

WHAT IS NEW IN 1.100

- Tally's answers are now cleaned before they are read. Tally sometimes puts an invisible control character at the end of a reply, and the reader used to give up on the whole reply when it did. The worst case was the ledger list: it came back empty and the app quietly used older names from the last sync. Now every reply is cleaned in one place, and a test holds it.
- The ledger name has to be Tally's own. If a name only starts the same ("Agarwal" for "Agarwal & Sons"), the app no longer guesses: it says which name in Tally is the closest and asks for the exact one. A voucher is never written against a name that Tally does not have, and no ledger is ever created from this app.
- Test company first. In Settings there is now a test company: the copy of your company you keep in Tally for the one-voucher check. The Rs 1 receipt goes only into that company, and nothing goes into your live company until that Rs 1 receipt has shown up in Tally's own Day Book. If Tally has the live company open when you press the Rs 1 test, it refuses.
- "What maps to what" on the Sync Process page. One button shows every field read from Tally and the field Munshiji keeps it in, plus the mapping of the last voucher written. Nothing is read by a column's position; Tally's own tag name is what is read.

WHAT IS NEW IN 1.99

- The window opens on the whole screen. Before, it opened at a smaller size and you had to maximise it yourself every time. It now takes the full desktop, with the taskbar still visible. Dragging it smaller still works, and closing it with the X still leaves Munshiji running in the background, exactly as before.
- An opening cover. A picture fills the whole window when Munshiji starts, then it fades away by itself after about a second - or at once if you click it or press any key. It always fills the window: it is cropped at the edges rather than leaving empty bands, and it re-fits itself when you maximise or drag the window to another size.
- The same picture at the top of the left menu, above the menu items, where the small round logo used to be. It is a header there, not a full picture, so it is cropped to that space and the menu below it stays as it was.
- The phone page opens with the same cover, fitted to the phone screen the same way, and it fades on its own.

WHAT IS NEW IN 1.98

- One button publishes the phone page. In Settings > Phone and cloud, "Publish the phone page" puts the page online using the same key file as the cloud relay: no GitHub repo, no token, no Pages step, and no extra Firebase setting. The address it gives is https://<your project>.web.app. If it cannot publish, it says why in Google's own words.
- Several buttons that did nothing now work: Save and Test on the GitHub card, Publish now, Choose folder on the Drive card, and Check for updates. They were sending an empty request; they now send what they should.
- Demo company. A button on the Sync Process page loads a made-up company - a few parties, twenty vouchers, four months of sales and a small bank statement - so you can see every screen, the phone page and the cloud route without touching your own Tally. The phone shows it with a SAMPLE DATA badge. Close it and sync again to bring your own books back.
- Phone from anywhere. Until now the phone worked only on your shop WiFi. Now the PC can send the same figures the phone already shows to your own Google account's cloud space, and the phone opens them from anywhere after you sign in with your own Google account. Only that account can read them; the cloud is a relay, your PC stays the master copy. If the PC is switched off, the phone says "Last sync: ... on your PC" so you always know how old the figures are. Turn it on in Settings > Phone and cloud.
- The phone page is published by Firebase (see above). The page holds no figures at all; they come from your own cloud space after sign-in.
- Entries from outside. An entry typed on the phone away from the WiFi waits in your own cloud space and appears in the same "Entries that came from the phone" list on the PC after the next sync. If you send it back with a reason, the phone shows that reason.
- Scan a bill or a bank statement. Off by default. In Settings > Scanning, paste your own Gemini API key and switch it on. A photo or PDF of a bill, or a bank statement, is sent to Google with your key to be read; we have no server and see nothing. What it reads comes back as a DRAFT that you check and correct. Nothing is added until you press the button, and nothing from a scan is ever written into Tally by itself.

WHAT TO DO

0. Extract this whole folder anywhere you like - Desktop, D: drive, a pen drive. Nothing is installed, nothing goes into Program Files, and there is no setup step. Keep the folder together: Munshi.exe and the phone folder stay side by side.
1. Open Tally. Open your company.
2. Leave Tally open.
3. Double-click Munshi.exe in this folder.
4. Your browser opens by itself. If it does not, look for the Munshiji icon near the clock and click it.
5. On the Sync Process page, press "Load companies from Tally".
6. Choose your company. Press "Incremental Sync".
7. Wait until the bar finishes.

HOW TO KNOW IT WORKED

- The four boxes on Sync Process are green and it says "All 4 checks passed".
- The page shows your voucher count and a Last sync time of a few minutes ago.
- The Dashboard shows your figures.

IF SOMETHING LOOKS WRONG

- "Tally is open" is red: Tally is closed. Open Tally, open the company, press "Check again".
- "Port 9000 is answering" is red: Tally is not running on this PC, or another program is holding that port. Close other Tally add-ons and press "Check again".
- "Company loaded" is red: no company is open in Tally. Open the company, then press "Load companies from Tally".
- A figure says "not read": Tally did not send that part. It is not zero. The line under it says what was missing.

THE PHONE

The WiFi page shows books. On the usual http:// PC address, Chrome cannot send entries or make an encrypted file. Use the secure Drive or file page if it is already set up. Entries already saved at the WiFi address stay there for you to read.

1. Keep the phone on the same WiFi as this PC.
2. On the Dashboard, find the Phone card. It shows one line: an address and a 4-digit code.
3. Open that address in the phone browser.
4. Type the 4-digit code once. After that the phone gets the data by itself.

WHAT MUNSHI CANNOT DO

- It does not make entries. No voucher, no receipt, no payment is created from here.
- Entries typed on the phone are saved on this PC as a file. They are not sent to Tally.
- It does not change your books. Nothing in Tally is added, edited or deleted.
- There is no button anywhere in this version that enters anything into Tally. The app no longer has any path that writes a voucher into Tally.
- It cannot show a figure Tally did not send. When something is missing it says "not read" instead of showing a zero.
- It needs Tally open only to fetch new data. To look at what is already saved, Tally can stay closed.

THE FILES IN THIS FOLDER

- Munshi.exe - the program. This is the one to run.
- An older Hisab-Connector.exe may still be in this folder. Leave it where it is. Do not run it.
- phone - the phone page files. Do not open them.
- README-ENGLISH.txt and README-HINDI.txt - this text.

YOUR DATA

- Everything stays on this PC. Nothing goes to any server.
- Your books file keeps its name: hisab-data.json. Your backups keep their names too. Nothing is renamed and nothing is deleted.
- Manual and automatic writing have separate switches. Automatic writing stays locked until the one-time Rs 1 test has passed.
- The Rs 1 test is one button in Settings, under Writing into Tally. The app sends one Rs 1 receipt and then reads Tally’s own Day Book to confirm it. The company, the party and the Cash side come from what Tally returns, so nothing is typed.
- If Tally shows a box, the entry card says so. Answer the box in Tally, then press Check Day Book on the card. The app reads the Day Book and settles it. Nothing is sent twice.

STOPPING IT

- Closing the window does not stop the program. It keeps running in the background and opens again at the next login.
- To stop it, open Settings and press Quit Munshiji. Tally can stay open.
- It opens as one copy only. If it is already running and you open it again, the window you already have comes to the front; a second copy does not start.

UPDATING

- When a newer version is ready, an Update button appears at the top of the page. Press it and wait. Munshiji closes, replaces itself and opens again.
- No Update button means you already have the newest version. That is not a fault.
- If you are given a zip file instead: close Munshiji first, then extract the zip into this folder and say yes when it asks to replace. This is the way to update when the Update button cannot reach the internet.

Version 1.56

=== 1.109 (15-Dec-2026) ===
- Sync no longer misses days: every sync re-reads the last 10 days, so entries added later the same day, back-dated entries, and altered or deleted vouchers all come through.
- Days Tally did not answer in time are asked again with 45 seconds. If still missing, the Sync screen says "DATA INCOMPLETE" and the next sync asks again.
- An altered voucher is no longer counted twice.
- Run one Full Sync after updating.
