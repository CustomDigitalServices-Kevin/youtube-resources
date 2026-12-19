# Copilot in Excel: Clean a Sales List and Build a Report

Video on the Kevin Tomas | Field-Tested AI channel (https://www.youtube.com/@kevintomasai), out on December 24, 2026, 12:00 New York time.

The sales file and the three prompts I use in the video, to clean the list and build the report in your own Excel on the web.

| File | Use in the video |
|---|---|
| `Contoso Coffee sales.xlsx` | The messy sales list, before any fix. Sheet "Sales", 120 rows, 7 columns. Put it in OneDrive, then open it in Excel on the web. |
| `prompts.txt` | The three prompts, in order: clean the list, build the report, add December. |

## What is wrong in the file

- Texas is written 4 ways (Texas, texas, TX, Tex.), and the other states too.
- 54 dates are saved as text, in several formats.
- 6 sales amounts are saved as text, such as "$1,225", so Excel does not count them.
- 8 orders are in the list twice: 1012, 1030, 1055, 1078 and 1101 are exact copies; 1024, 1061 and 1094 come back with the state written another way.

## The numbers to check

| Step | Total of the Sales column |
|---|---|
| Before cleaning (click the letter G) | 114,550 |
| After cleaning, 112 orders | 110,765 |

By state: California 39,745, New York 30,720, Texas 25,900, Florida 14,400. By month: September 29,010, October 35,095, November 46,660.

For the last prompt, I typed one December order at the end of the list: 1113, 12/01/2026, Litware, Texas, Espresso machine, 2 units, 900.

You need a Microsoft 365 plan with Copilot in Excel, and "Allow editing" turned on: with "Chat only", Copilot does not change your file. Copilot answers can vary between runs, and Copilot can make mistakes: check the totals above.

Contoso Coffee and its customers are fictional.

Microsoft Support:
- https://support.microsoft.com/en-us/excel/copilot/get-started-with-copilot-in-excel
- https://support.microsoft.com/en-us/excel/copilot/frequently-asked-questions-about-copilot-in-excel
