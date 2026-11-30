# Copilot Studio: Build a Sales Agent, Then Check Its Score

Video: https://youtu.be/4oE9hStQWmw (out on December 10, 2026, 12:00 New York time)

Files from the demo, to rebuild the agent in your own Copilot Studio environment.

| File | Use in the video |
|---|---|
| `instructions-en-v1.txt` | First version. Paste it into the agent's Instructions. The Alpine Ski House request comes back Hot with 100 points, with 15 out of 15 for Decision maker although final approval is unconfirmed. |
| `instructions-en-v2.txt` | Revised version: a missing field stays "not given", no guessed name, at most 2 questions, then wait before scoring. The same Alpine request comes back Hot at 85 points, with 0 for Decision maker. |
| `Fabrikam Catalog 2026.docx` | Upload it as a knowledge source and wait until it shows Ready. Packs, floor prices, installation times and sales rules. |
| `test-requests-en.txt` | The 3 test requests and the Tailspin follow-up. Open a new test session before each request; the follow-up goes in the same chat as the Tailspin request. |

Fabrikam, Alpine Ski House and Tailspin Toys are fictional companies. Prices are made up. Agent replies can vary between runs.

Microsoft Learn:
- Write agent instructions: https://learn.microsoft.com/microsoft-copilot-studio/authoring-instructions
- Upload files as a knowledge source: https://learn.microsoft.com/microsoft-copilot-studio/knowledge-add-file-upload
- Test your agent: https://learn.microsoft.com/microsoft-copilot-studio/authoring-test-bot
