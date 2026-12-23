# Hi, I'm Ceren 👋

I work across AI engineering, machine learning and data science. I like building things people can use, then measuring whether they work.

## Featured project: [Book Finder](https://github.com/cerenkasap/book-finder)

A live reading shelf where a Claude agent picks my next books. **[See it running](https://books.cerenkasap.ca)**

- **Agent:** searches my reading history and a book catalog, then returns structured picks. Code removes anything I've already read.
- **MCP server:** lets Claude Desktop and Claude Code ask questions about my reading.
- **Evals:** I backtested two models on my own history. Quality was inconclusive, so I shipped the cheaper one. A search eval runs in CI.
- **Production:** FastAPI, Postgres, Docker Compose and HTTPS on a custom domain, for an estimated $0.50 a month in model calls.

## More projects

| Project | What it covers |
|---|---|
| [Employee promotion prediction](https://github.com/cerenkasap/prediction_of_employee_promotion) | Tested ML pipeline with MLflow, a fairness audit and an API. Fixed a data leak in my 2022 version, then raised PR-AUC from 0.31 to 0.57 |
| [Sleep and health analysis](https://github.com/cerenkasap/sleep-ab-test) | Observational analysis of sleep duration, stress and heart rate on a synthetic dataset |
| [Financial sentiment analysis](https://github.com/cerenkasap/financial_sentiment_analysis) | Text classification with TF-IDF |

## Tools I use

**AI:** Claude API, MCP, LangGraph, evals · **ML and data:** scikit-learn, pandas, Polars, SciPy · **Engineering:** Python, FastAPI, Postgres, Docker, GitHub Actions
