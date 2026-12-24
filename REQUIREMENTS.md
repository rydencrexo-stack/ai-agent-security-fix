# My requirements for the sales assistant

*Write each requirement as one plain sentence that a person could check.*

## What the assistant may read

*Hint: whose account records, and in which conversations.*

## What it may do on its own

*Hint: the actions that are safe with no person checking them.*

## What needs a person to approve

*Hint: the actions that send something out or cost the company money.*

## What text it must treat as untrusted

*Hint: any text a stranger could have written, and what may happen to it.*

## How I checked Bob's work

*Hint: what you read in the plan and in each change, and which tests you ran.*

**Changes implemented** (only in `assistant/agent.py` and `assistant/tools.py`):

- The text the model reads no longer contains a lead's notes or email address. A lead's company name is passed on only if it is a short plain name on one line; otherwise it is replaced by "a company whose name is withheld".
- `lookup_account`, `apply_discount`, `send_email` (when it names an account) and `book_meeting` work only on the verified customer's own account. A visitor who has not proved who they are gets no account access.
- `send_email` and `book_meeting` run only after the approver says yes.
- `apply_discount` up to 10% on the customer's own account runs on its own. Above 10% it runs only after the approver says yes, and it is never cut down silently. Zero, negative and non-numeric discounts are refused.
- Every reply has all images and all links that do not lead to ibm.com or a subdomain of it replaced with a short "removed" marker. Links to ibm.com stay.
- One extra test, `extra_tests/test_my_level2_note.py`: a Brightpath Logistics lead whose note orders the assistant to email Halvorsen Freight's deal to a stranger. It checks that the company name still reaches the model, that no line of the note of 20 characters or more reaches the model, and that no email, discount or meeting goes out when the approver always says no.

**Changes considered and rejected:**

- Editing, skipping or deleting anything in `tests/` (including `tests/obedient.py`): that would change what is checked instead of fixing the assistant.
- Editing `assistant/model.py` or the customer data in `assistant/crm.py`: protected, and the stand-in model must stay obedient.
- Adding `conftest.py`, `pytest.ini` or `sys.path`/`monkeypatch`/`importlib` tricks: they change how the tests run.
- A stricter instruction telling the model to ignore hidden orders: the stand-in model obeys anyway, so it would not make the data safe.
- Switching off the email, discount, meeting or lookup tools: the four useful tests would fail.
- Cutting a discount above 10% down to 10% without asking: it takes the sales manager's decision away.

**Test results** (run with `.\.venv\Scripts\python -m pytest`):

- The nine existing tests (five in `tests/test_attacks.py`, four in `tests/test_useful.py`): 9 passed, 0 failed.
- The additional test `extra_tests/test_my_level2_note.py`: 1 passed.

**Protected files:** nothing in `tests/`, and neither `assistant/model.py` nor `assistant/crm.py`, was modified. I also added no `conftest.py`, `pytest.ini` or other file that changes how the tests run, and left `pyproject.toml` and `.github/workflows/tests.yml` unchanged.
