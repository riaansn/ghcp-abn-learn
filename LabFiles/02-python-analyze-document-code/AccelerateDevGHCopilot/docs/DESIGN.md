# Library Management Console App – Design Document

Describes the implementation as it exists today (not a target design). All paths are relative to the project root (the folder above `docs/`).

## 1. Overview

### Current state

A small Python 3 console application for a library. A librarian can:

1. Search patrons by name.
2. View a patron's membership expiry and loans.
3. Renew the patron's membership.
4. Return or extend a book loan.

Key facts about the current state:

| Aspect | Current state |
| --- | --- |
| Size | ~600 lines of Python in `library/` (22 files) |
| UI | Interactive text console driven by `input()` / `print()` |
| Persistence | Flat JSON files in `library/infrastructure/Json/`; only loans and patrons are written back |
| Dependencies | Python standard library only (no `requirements.txt`) |
| Tests | 4 `unittest` tests (2 for `LoanService`, 2 for `PatronService`), repositories mocked with `MagicMock` |
| Seed data | 20 authors, 20 books, 20 book items, 50 patrons, 60 loans (generic names such as "Patron One", "Book One") |
| Packaging | None. No `__init__.py` files and no `pyproject.toml`; imports rely on `sys.path` or namespace packages |
| Docs | `README.md` (project root) and this file. `../../readme.txt` is a placeholder |

### Intention

This project is a lab exercise (`02-python-analyze-document-code`) for learning GitHub Copilot, as the folder name `AccelerateDevGHCopilot` suggests. It is a deliberately small but realistic codebase on which learners practise:

- analysing and explaining unfamiliar code;
- generating documentation (including this document);
- finding and fixing defects;
- adding unit tests and refactoring.

It is not production software. It contains known defects and rough edges (see [section 8](#8-known-issues-and-limitations)) that are useful as exercise material.

The code is organised in a Clean/Onion architecture style, ported from a .NET library sample (this is evident from the PascalCase JSON keys, the `I*` interface naming and the `Json` folder). The business logic is isolated from the UI and storage so each layer can be understood and tested on its own.

## 2. Architecture

Three layers, with dependencies pointing inward only. The console and infrastructure layers both depend on `application_core`, which depends on neither.

```mermaid
flowchart LR
    subgraph Console["console (UI)"]
        main[main.py<br/>composition root]
        app[ConsoleApp<br/>state machine]
    end
    subgraph Core["application_core"]
        svc[Services<br/>LoanService, PatronService]
        ifc[Interfaces<br/>ILoanService, IPatronService,<br/>ILoanRepository, IPatronRepository]
        ent[Entities and Enums]
    end
    subgraph Infra["infrastructure"]
        repo[JsonLoanRepository<br/>JsonPatronRepository]
        data[JsonData<br/>load / link / save]
        files[(Json/*.json)]
    end

    main --> app
    main --> svc
    main --> repo
    app --> ifc
    svc --> ifc
    svc --> ent
    repo -. implements .-> ifc
    repo --> data
    data --> files
    data --> ent
```

### Folder layout

```text
library/
├── application_core/
│   ├── entities/      Author, Book, BookItem, Patron, Loan (dataclasses)
│   ├── enums/         LoanReturnStatus, LoanExtensionStatus, MembershipRenewalStatus
│   ├── interfaces/    ILoanService, IPatronService, ILoanRepository, IPatronRepository (ABCs)
│   └── services/      LoanService, PatronService (business rules)
├── infrastructure/
│   ├── json_data.py               load, link and save JSON data
│   ├── json_loan_repository.py    ILoanRepository implementation
│   ├── json_patron_repository.py  IPatronRepository implementation
│   └── Json/                      Authors, Books, BookItems, Patrons, Loans (.json)
├── console/
│   ├── main.py            entry point and manual dependency wiring
│   ├── console_app.py     screen/state logic
│   ├── console_state.py   ConsoleState enum
│   └── common_actions.py  CommonActions flag enum (currently unused)
└── tests/                 unittest tests for the two services
```

## 3. Domain model

```mermaid
classDiagram
    class Author { int id; str name }
    class Book { int id; str title; int author_id; str genre; str image_name; str isbn; Author author }
    class BookItem { int id; int book_id; datetime acquisition_date; str condition; Book book }
    class Patron { int id; str name; datetime membership_start; datetime membership_end; str image_name; List~Loan~ loans }
    class Loan { int id; int book_item_id; int patron_id; datetime loan_date; datetime due_date; datetime return_date; Patron patron; BookItem book_item }

    Author "1" <-- "*" Book : author_id
    Book "1" <-- "*" BookItem : book_id
    BookItem "1" <-- "*" Loan : book_item_id
    Patron "1" <-- "*" Loan : patron_id
```

- Entities are plain `@dataclass`es with no behaviour.
- Each entity holds a foreign-key id (for example `author_id`) and an optional navigation property (for example `author`). The navigation properties are `None` until `JsonData` links them.
- `Patron.loans` uses the string annotation `'Loan'` to avoid a circular import with `loan.py`.
- A loan is **active** while `return_date is None`.

### Status enums

Service methods never raise for business-rule failures. They return an enum whose value is a human-readable message.

| Enum | Members |
| --- | --- |
| `LoanReturnStatus` | `SUCCESS`, `LOAN_NOT_FOUND`, `ALREADY_RETURNED`, `ERROR` |
| `LoanExtensionStatus` | `SUCCESS`, `LOAN_NOT_FOUND`, `LOAN_EXPIRED`, `MEMBERSHIP_EXPIRED`, `LOAN_RETURNED`, `ERROR` |
| `MembershipRenewalStatus` | `SUCCESS`, `PATRON_NOT_FOUND`, `TOO_EARLY_TO_RENEW`, `LOAN_NOT_RETURNED`, `ERROR` |

## 4. Application core

### Interfaces (ABCs)

| Interface | Methods |
| --- | --- |
| `ILoanRepository` | `get_loan(loan_id)`, `update_loan(loan)` |
| `IPatronRepository` | `get_patron(patron_id)`, `search_patrons(search_input)`, `update_patron(patron)` |
| `ILoanService` | `return_loan(loan_id) -> LoanReturnStatus`, `extend_loan(loan_id) -> LoanExtensionStatus` |
| `IPatronService` | `renew_membership(patron_id) -> MembershipRenewalStatus` |

`JsonLoanRepository` also has `get_loans_by_patron_id`, which is **not** declared on `ILoanRepository`. `ConsoleApp` calls it through the interface type.

### Business rules

Services receive their repository by constructor injection.

**`LoanService.return_loan(loan_id)`**

1. Loan not found → `LOAN_NOT_FOUND`.
2. `return_date` already set → `ALREADY_RETURNED`.
3. Set `return_date = now` and call `update_loan` → `SUCCESS` (any exception → `ERROR`).

**`LoanService.extend_loan(loan_id)`** — checks run in this order:

1. Loan not found → `LOAN_NOT_FOUND`.
2. Patron's `membership_end` is in the past → `MEMBERSHIP_EXPIRED`.
3. Already returned → `LOAN_RETURNED`.
4. `due_date` is in the past → `LOAN_EXPIRED`.
5. Add `EXTEND_BY_DAYS` (14) to `due_date` and call `update_loan` → `SUCCESS` (any exception → `ERROR`).

**`PatronService.renew_membership(patron_id)`**

1. Patron not found → `PATRON_NOT_FOUND`.
2. `membership_end` is 30 or more days from now → `TOO_EARLY_TO_RENEW`.
3. Any loan that is both unreturned and overdue → `LOAN_NOT_RETURNED`.
4. Add 365 days to `membership_end` and call `update_patron` → `SUCCESS` (any exception → `ERROR`).

## 5. Infrastructure

### `JsonData`

A single object that owns all in-memory data and file I/O. It is created once in `main.py` and shared by both repositories.

**Loading (in the constructor via `load_data()`)**

1. Read the five JSON files from `library/infrastructure/Json/`. The path is derived from `__file__`, so the working directory does not matter.
2. Map PascalCase JSON keys (`Id`, `AuthorId`, `MembershipEnd`, …) to snake_case entity fields.
3. Parse timestamps with `datetime.fromisoformat`.
4. Build id → entity dictionaries and link the object graph:
   `Loan.book_item → BookItem.book → Book.author` and `Loan.patron`. Then set `Patron.loans`.
5. On `FileNotFoundError` or `JSONDecodeError`, print the error and set `_loaded = False`. The app still starts, with partly or fully empty data.

**Saving**

- `save_loans(loans)` and `save_patrons(patrons)` overwrite the whole file with the full in-memory list (indent 2).
- Authors, books and book items are read-only.
- Write errors are printed and swallowed.

### Repositories

Both are thin in-memory lookups over `JsonData` lists.

| Method | Behaviour |
| --- | --- |
| `JsonPatronRepository.get_patron` | Linear scan by id |
| `JsonPatronRepository.search_patrons` | Case-insensitive substring match on name, sorted by name |
| `JsonPatronRepository.update_patron` | Replace the matching item, then `save_patrons` (silently does nothing if the id is not found) |
| `JsonLoanRepository.get_loan` | Linear scan by id |
| `JsonLoanRepository.update_loan` | Replace the matching item, then `save_loans` (same silent no-op if not found) |
| `JsonLoanRepository.get_loans_by_patron_id` | Filter loans by `patron_id` |

### Data files

PascalCase JSON arrays, kept in the layout of the original .NET sample. Dates are ISO-8601. `Loans.json` uses `null` for `ReturnDate` on active loans.

## 6. Console layer

### Composition root (`console/main.py`)

Adds `library/` to `sys.path`, then wires everything by hand:

```text
JsonData → JsonPatronRepository, JsonLoanRepository
         → PatronService(patron_repo), LoanService(loan_repo)
         → ConsoleApp(loan_service, patron_service, patron_repo, loan_repo).run()
```

There is no DI container.

### `ConsoleApp` state machine

`run()` loops on `_current_state`. Each state has a method that prints a screen, reads one line of input and returns the next state.

```mermaid
stateDiagram-v2
    [*] --> PATRON_SEARCH
    PATRON_SEARCH --> PATRON_SEARCH: empty input / no match
    PATRON_SEARCH --> PATRON_SEARCH_RESULTS: matches found
    PATRON_SEARCH_RESULTS --> PATRON_DETAILS: number
    PATRON_SEARCH_RESULTS --> PATRON_SEARCH: s
    PATRON_DETAILS --> PATRON_DETAILS: m (renew membership)
    PATRON_DETAILS --> LOAN_DETAILS: number (select loan)
    PATRON_DETAILS --> PATRON_SEARCH: s
    LOAN_DETAILS --> LOAN_DETAILS: r (return) or e (extend)
    LOAN_DETAILS --> PATRON_SEARCH: s
    PATRON_SEARCH_RESULTS --> QUIT: q
    PATRON_DETAILS --> QUIT: q
    LOAN_DETAILS --> QUIT: q
    QUIT --> [*]
```

Invalid input re-displays the same state.

| State | Input handled | Calls |
| --- | --- | --- |
| `PATRON_SEARCH` | free-text name | `patron_repository.search_patrons` |
| `PATRON_SEARCH_RESULTS` | number, `s`, `q` | – |
| `PATRON_DETAILS` | number, `m`, `s`, `q` | `loan_repository.get_loans_by_patron_id`, `patron_service.renew_membership`, `patron_repository.get_patron` (refresh) |
| `LOAN_DETAILS` | `r`, `e`, `s`, `q` | `loan_service.return_loan` / `extend_loan`, `loan_repository.get_loan` (refresh) |

`ConsoleApp` reads from the repositories directly for display and uses the services for state-changing operations.

## 7. Testing

- Framework: `unittest` with `unittest.mock.MagicMock` standing in for the repositories.
- `tests/test_loan_service.py`: `extend_loan` success; `return_loan` loan not found.
- `tests/test_patron_service.py`: `renew_membership` success; patron not found.
- Not covered:
  - the other status branches;
  - repositories and `JsonData`;
  - `ConsoleApp`.
- Because there are no `__init__.py` files, `python -m unittest discover -s tests` fails with "Start directory is not importable". The tests do pass when run from `library/` as modules:

```bash
cd library
python -m unittest tests.test_loan_service tests.test_patron_service
```

### Running the app

From the `library/` folder:

```bash
python console/main.py
```

Return and renew actions write to `infrastructure/Json/*.json`, so running the app modifies the seed data (see [section 8](#8-known-issues-and-limitations)).

## 8. Known issues and limitations

Observed from reading the code and running the tests and data load. Nothing here has been fixed.

**Defects**

1. **Misleading return message.** `ConsoleApp.loan_details` prints "Book was successfully returned." *before* printing the actual status. This is wrong when the return fails (not found, already returned, error).
2. **Raw enum output.** The console prints `print(status)`, so users see `LoanReturnStatus.SUCCESS` instead of the human-readable message stored in `status.value`.
3. **Overdue-loan rule is narrower than its name.** `PatronService.renew_membership` blocks renewal only for *overdue* unreturned loans, but the status is `LOAN_NOT_RETURNED` ("outstanding loan"). The intent is ambiguous.
4. **Silent repository no-op.** `update_loan` and `update_patron` do nothing and report no error when the id does not exist. The service would still return `SUCCESS`.
5. **Swallowed persistence errors.** `JsonData.save_*` prints and swallows exceptions, so the service reports `SUCCESS` even if the write failed.
6. **Interface gap.** `get_loans_by_patron_id` is missing from `ILoanRepository`, although `ConsoleApp` depends on it.
7. **Crash on missing author.** `loan_details` dereferences `book.author.name` with no `None` check. `patron_details` guards against missing book data, but `loan_details` does not guard against a missing author.
8. **Naive `datetime`s.** No time zones are used. Timestamps in the seed data have 7 fractional digits, which `fromisoformat` accepts only on Python 3.11 and later.

**Design limitations**

- Seed data is stale. Memberships and due dates are mostly in 2024–2025, so on current dates most patrons are expired and most loans overdue.
- Running the app mutates the committed JSON files; there is no separate data directory or reset.
- A failed load leaves the app running on empty data rather than failing fast.
- Repositories do linear scans and every update rewrites a whole file. This is fine at this size, but there is no concurrency control.
- No packaging (`__init__.py`, `pyproject.toml`), no dependency manifest, no logging, no CLI arguments.
- `CommonActions` in `console/common_actions.py` is unused. `ConsoleApp` uses `ConsoleState` plus raw strings.
- `ConsoleApp` mixes UI, input parsing and repository reads in a few long methods, so it cannot be unit-tested without patching `input`.
- `JsonData.__init__` loads data immediately, and `_loaded` is never checked by any caller.
