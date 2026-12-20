# Compare 3 Supplier Quotes With Copilot and Excel

Video: https://youtu.be/p2Ezu7atXe4 (out on December 29, 2026, 12:00 New York time)

The three supplier quotes and the prompt I use in the video. Attach the 3 PDFs in Copilot Chat, paste the prompt, and Copilot builds an Excel file with one row per item and per supplier, plus a second tab that adds up each quote.

| File | Use in the video |
|---|---|
| `Adventure Works Quote.pdf` | One page. The printed total is wrong by $100. |
| `Fabrikam Quote.pdf` | Two pages. Monitor arms are sold in boxes of 2, and a 5% discount comes off the subtotal. |
| `Northwind Quote.pdf` | One page, with a $150 delivery fee. |
| `prompt.txt` | The prompt to paste in Copilot Chat, after the 3 PDFs. |

## The numbers to check

| Supplier | Total printed on the quote | Lines added up |
|---|---|---|
| Adventure Works | 6,690.00 | 6,720.00 + 70.00 delivery = 6,790.00 |
| Fabrikam | 6,718.40 | 7,072.00 - 353.60 discount, free delivery = 6,718.40 |
| Northwind Traders | 7,204.00 | 7,054.00 + 150.00 delivery = 7,204.00 |

Adventure Works looks cheapest if you trust its printed total. Once the lines are added up, Fabrikam is cheapest at 6,718.40.

You need a Microsoft 365 plan with Copilot. Copilot answers can vary between runs, and the chat message can say "no differences" while the second tab shows one: open the second tab and check the totals above.

The companies, items and prices are fictional.
