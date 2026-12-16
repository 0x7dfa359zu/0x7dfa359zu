# I build AI tools around the way people already work

I run a business in Japan. My part in software development is to define the problem, specify what must never happen and test whether the result works for the people using it. I use AI assistants to write code.

## [Post2Test](https://github.com/0x7dfa359zu/post2test)

A user says a canceled booking came back. What did they observe, and what should a developer test next?

Post2Test turns a public X post or pasted report into a GitHub issue and acceptance tests in English or Japanese. The Grok integration checks the post ID against X Search citations before analysis. A report with too little evidence produces questions instead of invented steps.

[Read the Grok Chat test](https://github.com/0x7dfa359zu/post2test/tree/main/evaluation/grok). Grok preserved the original Japanese quote. One of its two proposed tests goes beyond the request.

**[Try the fixed demo](https://0x7dfa359zu.github.io/post2test/)** · [Read the implementation](https://github.com/0x7dfa359zu/post2test/blob/main/src/grok_client.py) · [See the tests](https://github.com/0x7dfa359zu/post2test/tree/main/tests)

## [Paper to Ledger](https://github.com/0x7dfa359zu/paper-to-ledger)

Two invoices have the same amount. Should a system merge them?

This anonymized case study describes how we kept handwritten payment requests, used AI to reduce retyping and left approval decisions with people. The walkthrough uses fictional records so anyone can try the review rules without access to the internal system.

[Inspect the Grok image test](https://github.com/0x7dfa359zu/paper-to-ledger/tree/main/evaluation/grok). In two chats, Grok left all six masked totals blank when instructed and flagged all three mismatches. The same six invoices appeared twice.

**[Compare four fictional cases](https://0x7dfa359zu.github.io/paper-to-ledger/)** · [Read the case study](https://github.com/0x7dfa359zu/paper-to-ledger#what-changed)
