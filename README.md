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

- **[Employee promotion prediction](https://github.com/cerenkasap/prediction_of_employee_promotion):** ranks employees for promotion review from HR records. **[Try the live API](https://promotion.cerenkasap.ca).** On held-out employees, 83% of the people it flags were promoted, against 8.5% of employees overall, and it finds about 4 in 10 promotions. It has a fairness audit, automated retraining, and quality checks that stop a worse model from being released.
- **[Sleep and health analysis](https://github.com/cerenkasap/sleep-ab-test):** looks at how stress and heart rate vary with sleep duration in a synthetic dataset, adjusting for age, gender and occupation.
- **[Book ratings](https://github.com/cerenkasap/book_ratings):** predicts a book's average Goodreads rating from details such as author, publisher and length. On held-out books its error is 21% lower than always guessing the median, mostly for authors it already knows. Includes a tested Flask API.

### Language and LLMs

- **[Market summary agent](https://github.com/cerenkasap/market-summary-agent):** a LangGraph agent that explains a stock's latest price move using real prices and headlines. The model chooses what to research, Python calculates every number, and code checks each draft for unsupported numbers and uncited reasons.
- **[Financial sentiment analysis](https://github.com/cerenkasap/financial_sentiment_analysis):** classifies financial news and stock tweets as negative, neutral or positive. It reaches 80% accuracy on held-out sentences, where always guessing the largest class gets 49%. I chose a small model that trains in seconds on a CPU over a slightly more accurate one that needs a large download.
- **[Restaurant review analysis](https://github.com/cerenkasap/restaurant_review_analysis):** classifies one-sentence restaurant reviews as positive or negative. **[Try the live demo](https://reviews.cerenkasap.ca).** It uses sentence embeddings with logistic regression, runs on a CPU with no API key, and reaches 90% cross-validated accuracy, where always guessing one class gets 50%.

## Tools I use

**AI:** Claude API, MCP, LangGraph, evals · **ML and data:** scikit-learn, pandas, Polars, SciPy · **Engineering:** Python, FastAPI, Postgres, Docker, GitHub Actions
