# 07 - Reviewing AI-written tests

Start with one promise from the change request. For example, "an order of
$50 or more qualifies for the discount." Ask which wrong answers would
violate that promise, then check that at least one test would catch each
one. A test generated from the implementation has often inherited the
same assumptions as the implementation.

## Read the assertion before the setup

- **Mirrors the implementation.** An assertion that computes the expected
  value with the same branch or helper cannot tell you whether that branch
  is right. Write the expected value from the contract. At a $50 minimum,
  4,999 cents is ineligible and 5,000 cents is eligible.
- **Mocks the behavior under test.** When reviewing an order writer, stub
  the external payment service if needed. Keep the real order writer and
  assert that it records the correct status. A test that mocks the writer
  and checks that its own mock returned "paid" proves little.
- **Uses a large, unreviewed snapshot.** Assert the fields a reader relies
  on first, such as the total and currency. Keep a snapshot for a stable
  public document only if reviewers can read the diff and understand why a
  changed line is intentional.

## Run one mutation experiment

The example below uses Python 3.12 and [mutmut](https://mutmut.readthedocs.io/en/latest/).
An example run used mutmut 3.6.0 and pytest 8.4.2. Create the following
files in an empty directory.

`src/discount.py`

```python
def eligible(total_cents):
    return total_cents >= 5_000
```

`tests/test_discount.py`

```python
from discount import eligible


def test_discount():
    assert eligible(7_500)
    assert not eligible(1_000)
```

`pyproject.toml`

```toml
[tool.mutmut]
source_paths = ["src"]
pytest_add_cli_args_test_selection = ["tests/test_discount.py"]

[tool.pytest.ini_options]
pythonpath = ["src"]
```

Run in a disposable virtual environment:

```sh
python -m venv .venv
. .venv/bin/activate
python -m pip install mutmut==3.6.0 pytest==8.4.2
python -m pytest -q
mutmut run
mutmut results
```

The original test passes, and two mutations survive. Use
`mutmut show discount.x_eligible__mutmut_1` to inspect the first diff.
One mutation replaces `>=` with `>`. The other raises the minimum to
5,001 cents. Both accept 7,500 and reject 1,000, so the test misses the
same user-visible error in both cases.

Add a boundary assertion based on the requirement:

```python
def test_discount_at_the_threshold():
    assert eligible(5_000)
```

Re-run `python -m pytest -q` and `mutmut run`. The example now kills both
mutations, meaning at least one test failed against each altered program.

## Keep the review small

Start with a changed module and the tests that exercise its contract.
Inspect a surviving mutation before adding tests. Some survivors change a
private detail without changing an observable result, or are equivalent over
all valid inputs. For those, record the reason and move on. Avoid treating a
repo-wide mutation score as a substitute for reviewing the diff.

If the tool cannot run in your environment, use the manual
[30-second mutation check](03-reviewing-ai-code.md#mutation-check-in-30-seconds)
on a clean branch and revert the deliberate edit after the test.
