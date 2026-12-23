# Hi, I'm Ceren 👋

I work across AI engineering, machine learning and data science. I like building things people can use, then measuring whether they work.

## Featured project: [Book Finder](https://github.com/cerenkasap/book-finder)

A live reading shelf where a Claude agent picks my next books. **[See it running](https://books.cerenkasap.ca)**

- **Agent:** searches my reading history and a book catalog, then returns structured picks. Code removes anything I've already read.
- **MCP server:** lets Claude Desktop and Claude Code ask questions about my reading.
- **Evals:** I backtested two models on my own history. Quality was inconclusive, so I shipped the cheaper one. A search eval runs in CI.
- **Production:** FastAPI, Postgres, Docker Compose and HTTPS on a custom domain, for an estimated $0.50 a month in model calls.

## More projects

### Machine learning and data science

- **[Employee promotion prediction](https://github.com/cerenkasap/prediction_of_employee_promotion):** ranks employees for promotion review from HR records. **[Try the live API](https://promotion.cerenkasap.ca).** I found a data leak in my 2022 version, fixed it, and then raised PR-AUC from 0.31 to 0.57. It also has a fairness audit, automated retraining, and quality checks that stop a worse model from being released.
- **[Sleep and health analysis](https://github.com/cerenkasap/sleep-ab-test):** looks at how stress and heart rate vary with sleep duration in a synthetic dataset, adjusting for age, gender and occupation.
- **[Book ratings](https://github.com/cerenkasap/book_ratings):** predicts a book's average Goodreads rating from details such as author, publisher and length. On held-out books its error is 21% lower than always guessing the median, mostly for authors it already knows. Includes a tested Flask API.

### Language and LLMs

- **[Market summary agent](https://github.com/cerenkasap/market-summary-agent):** a LangGraph agent that explains a stock's latest price move using real prices and headlines. The model chooses what to research, Python calculates every number, and code checks each draft for unsupported numbers and uncited reasons.
- **[Financial sentiment analysis](https://github.com/cerenkasap/financial_sentiment_analysis):** classifies financial news and stock tweets as negative, neutral or positive, with 80% accuracy on held-out sentences (always guessing the largest class gets 49%). The rebuild fixed a data leak and contradictory labels in my 2022 version.
- **[Restaurant review analysis](https://github.com/cerenkasap/restaurant_review_analysis):** classifies restaurant reviews as positive or negative. I found that my 2022 text cleaning deleted the word "not", then rebuilt the model with sentence embeddings and raised cross-validated accuracy from 78% to 90%.

## Tools I use

**AI:** Claude API, MCP, LangGraph, evals · **ML and data:** scikit-learn, pandas, Polars, SciPy · **Engineering:** Python, FastAPI, Postgres, Docker, GitHub Actions
