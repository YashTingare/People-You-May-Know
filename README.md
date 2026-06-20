# 🔗 People You May Know — A Social Network Recommender in Pure Python

A lightweight simulation of a social platform's recommendation engine, built entirely with Python's **standard library** and JSON files as a mock database. No pandas, no numpy, no SQL — just plain Python, dictionaries, and sets.

This project recreates one features you've seen on every social app:

- **People You May Know** — suggests new friends based on mutual connections

## Why pure Python?

The goal of this project was to understand the *logic* behind recommendation systems before reaching for libraries that hide it. Everything here — deduplication, filtering, graph traversal, scoring, sorting — is done with core Python data structures.

## Project Structure

```
.
├── dumpdata.json              # Raw, messy sample data (duplicates, missing fields, inactive users)
├── data.json                  # Sample dataset used in the data-loading demo
├── clean_data.json            # Output of the cleaning pipeline
├── cleaning_data.ipynb        # Cleans raw data: dedupes friends, drops blank names & inactive users
├── loading_data.ipynb         # Loads a JSON dataset and pretty-prints users & pages
├── people_you_may_know.ipynb  # Friend-suggestion engine (mutual-friend scoring)
└── page_you_may_like.ipynb    # Page-recommendation engine (work in progress)
```

## How It Works

### 1. Data Cleaning (`cleaning_data.ipynb`)
- Removes users with missing or blank names
- Deduplicates each user's friend list
- Drops "inactive" users with no friends *and* no liked pages
- Deduplicates the pages list

### 2. People You May Know (`people_you_may_know.ipynb`)
A classic two-hop, friend-of-a-friend algorithm:

1. Build a lookup table: `{user_id: set(friend_ids)}`
2. For the target user, look at each direct friend's friends
3. Score every candidate by how many mutual friends they share with the target
4. Sort candidates by score, highest first

```python
people_you_may_know(1, data)
# -> [4, 6, 8]
```

## Sample Data Format

```json
{
  "id": 1,
  "name": "Amit",
  "friends": [2, 3, 7],
  "liked_pages": [101, 105]
}
```

## Getting Started

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
jupyter notebook
```

No installation required beyond Python 3 and Jupyter — everything uses the standard library.

## Roadmap

- [ ] Finish `page_you_may_like.ipynb`
- [ ] Refactor notebooks into reusable `.py` modules
- [ ] Add a small test suite


## License

MIT — feel free to fork, learn from, or build on this.
