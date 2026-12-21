# Harness playground

A tiny library-loan module used to practise the coding agent harness. It has five known bugs, each tracked as a GitHub issue.

```bash
pip install -r requirements.txt
python -m pytest -q        # 5 failed, 3 passed until the bugs are fixed
```

- `library.py`: checkouts, returns, late fees and title search
- `tests/test_library.py`: 8 tests, one per reported bug plus 3 for behaviour that already works
