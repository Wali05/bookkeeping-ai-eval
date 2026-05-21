# SaaS Bookkeeping AI Eval

A benchmark for measuring LLM reliability on SaaS startup transaction categorization. 20 transactions grounded in standard Chart of Accounts rules, tested across 3 prompting strategies.

## Key Findings

| Strategy          | Correct | Total | Accuracy |
|-------------------|---------|-------|----------|
| Zero-shot         |    1    |  20   |   5%     |
| Few-shot          |    7    |  20   |   35%    |
| Chain-of-thought  |    1    |  20   |   5%     |

- Model defaults to "Software & Subscriptions" for all cloud infrastructure — AWS EC2, OpenAI API, Cloudflare — at 100% confidence. Correct answer for all three is COGS.
- Chain-of-thought provided zero improvement over zero-shot in this domain.
- Overconfidence is the core risk: 90%+ of wrong answers came with 95–100% stated confidence.

## Benchmark

The `transactions.csv` is reusable — run any model or prompting strategy against the same ground truth. Each transaction includes an accounting citation (GAAP, IRS, standard Chart of Accounts) so correct answers are defensible, not opinion-based.

## Files

- `eval.ipynb` — full experiment notebook
- `transactions.csv` — 20-transaction benchmark with ground truth and accounting citations
- `results.csv` — raw model outputs
- `requirements.txt` — dependencies

## Run It

1. `pip install google-generativeai pandas python-dotenv`
2. Copy `.env.example` to `.env` and add your `GEMINI_API_KEY`
3. `jupyter notebook eval.ipynb`