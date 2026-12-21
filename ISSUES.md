# Five issues for your practice repo

Paste each one into **Issues → New issue** on your repo (title in the title box, everything under "Body" in the description). Open them in this order and they'll be numbered #1 to #5.

> **Why each issue has its own test command:** all five bugs start out broken. If you fix one issue and run the *whole* suite, the other four still fail, the harness never sees green, and it won't open a PR. So each run checks only the test for that issue plus the three tests that already pass (so nothing else breaks).

---

## Issue 1

**Title:** Members can borrow a book when no copies are left

**Body:**
```
When the last copy of a book is checked out, another member can still check it out.
The available count then goes negative.

Steps to reproduce:
    lib = Library()
    lib.add_book("111", "The Hobbit", copies=1)
    lib.checkout("111", "ana")
    lib.checkout("111", "ben")   # should fail, but succeeds
    lib.available("111")         # -1

Expected: the second checkout raises LoanError and available("111") stays 0.

Failing test: tests/test_library.py::test_cannot_borrow_when_no_copies_left
```

**Run:**
```powershell
python cli.py --issue https://github.com/<you>/<repo>/issues/1 --no-pr --test-command "python -m pytest -q tests/test_library.py -k 'no_copies or checkout_reduces or return_restores or short_late'"
```

---

## Issue 2

**Title:** Loan limit lets members hold 4 books instead of 3

**Body:**
```
MAX_LOANS is 3, but a member can check out a fourth book before LoanError is raised.

Steps to reproduce:
    lib = Library()
    lib.add_book("222", "Dune", copies=5)
    for _ in range(4):
        lib.checkout("222", "ana")   # the 4th call should fail
    len(lib.loans["ana"])            # 4

Expected: the 4th checkout raises LoanError and the member keeps 3 loans.

Failing test: tests/test_library.py::test_loan_limit_is_three
```

**Run:**
```powershell
python cli.py --issue https://github.com/<you>/<repo>/issues/2 --no-pr --test-command "python -m pytest -q tests/test_library.py -k 'loan_limit or checkout_reduces or return_restores or short_late'"
```

---

## Issue 3

**Title:** Returning a book the member never borrowed adds a phantom copy

**Body:**
```
return_book() adds a copy back to the shelf even when the member never borrowed that book.
Our stock counts drift upward over time.

Steps to reproduce:
    lib = Library()
    lib.add_book("222", "Dune", copies=5)
    lib.return_book("222", "ana")    # ana never borrowed it
    lib.available("222")             # 6

Expected: return_book raises LoanError and available("222") stays 5.

Failing test: tests/test_library.py::test_returning_unborrowed_book_is_rejected
```

**Run:**
```powershell
python cli.py --issue https://github.com/<you>/<repo>/issues/3 --no-pr --test-command "python -m pytest -q tests/test_library.py -k 'unborrowed or checkout_reduces or return_restores or short_late'"
```

---

## Issue 4

**Title:** Late fees are not capped at MAX_FEE

**Body:**
```
Late fees should never exceed MAX_FEE ($10.00), but long-overdue books keep growing.

Steps to reproduce:
    Library().late_fee(365)   # 91.25

Expected: 10.0

Failing test: tests/test_library.py::test_late_fee_is_capped
```

**Run:**
```powershell
python cli.py --issue https://github.com/<you>/<repo>/issues/4 --no-pr --test-command "python -m pytest -q tests/test_library.py -k 'capped or checkout_reduces or return_restores or short_late'"
```

---

## Issue 5

**Title:** Search is case-sensitive: "dune" doesn't find "Dune"

**Body:**
```
Searching only matches when the capitalisation is exactly right.

Steps to reproduce:
    lib = Library()
    lib.add_book("222", "Dune")
    lib.search("dune")     # []

Expected: ["Dune"]. Search should ignore case for both the query and the titles.

Failing test: tests/test_library.py::test_search_ignores_case
```

**Run:**
```powershell
python cli.py --issue https://github.com/<you>/<repo>/issues/5 --no-pr --test-command "python -m pytest -q tests/test_library.py -k 'ignores_case or checkout_reduces or return_restores or short_late'"
```

---

# Steps

1. **Upload the files.** On your repo's main page click **Add file → Upload files**, drag in `library.py`, the `tests` folder, `requirements.txt`, `README.md` and `.gitignore`, then **Commit changes**. (Windows hides files starting with a dot; if `.gitignore` won't drag in, skip it, it's optional.)
2. **Open the five issues** above.
3. **Set your token.** In the harness's `.env`, set `GITHUB_TOKEN`. A fine-grained token scoped to just this repo needs **Issues: Read**, **Contents: Read and write** and **Pull requests: Read and write**. Also set `GEMINI_API_KEY` and `E2B_API_KEY`.
4. **Dry run.** From the harness folder, run issue 1's command with your username and repo name filled in. `--no-pr` means it fixes and tests the bug but pushes nothing.
5. **Open a real PR.** When the dry run looks right, run the same command without `--no-pr`. You'll see the PR title and description and get a final yes/no before anything is pushed. It opens as a draft that says `Fixes #1`, so merging it closes the issue.
6. **Repeat** for issues 2 to 5. Each run clones your repo fresh, so merge the previous PR first if you want each fix to build on the last.

**Using the web UI instead:** paste the issue URL, open **More options**, switch off **Open a pull request** for the dry run, and paste the issue's test command (the part inside the outer double quotes), for example:
```
python -m pytest -q tests/test_library.py -k 'ignores_case or checkout_reduces or return_restores or short_late'
```

These commands work the same in PowerShell, Command Prompt, bash and zsh.

**Want one big PR instead?** Open a sixth issue titled "Fix all five library bugs" that links #1 to #5, and run it with no `--test-command`. The whole suite runs and has to go fully green.
