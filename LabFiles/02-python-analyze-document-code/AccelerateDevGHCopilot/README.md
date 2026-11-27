# Library App

## Description

Library App is a Python console application for managing a small library. A librarian can search for patrons by name, view a patron's membership and loans, renew memberships, and return or extend book loans.

The code follows a layered (Clean Architecture) design that separates business logic from the console UI and from data storage. Data is stored in JSON files, and the app uses only the Python standard library.

For a detailed description of the current implementation, see [DESIGN.md](docs/DESIGN.md).

## Project Structure

- `library/`
  - `application_core/`
    - `entities/`
      - `author.py`
      - `book.py`
      - `book_item.py`
      - `loan.py`
      - `patron.py`
    - `enums/`
      - `loan_extension_status.py`
      - `loan_return_status.py`
      - `membership_renewal_status.py`
    - `interfaces/`
      - `iloan_repository.py`
      - `iloan_service.py`
      - `ipatron_repository.py`
      - `ipatron_service.py`
    - `services/`
      - `loan_service.py`
      - `patron_service.py`
  - `console/`
    - `common_actions.py`
    - `console_app.py`
    - `console_state.py`
    - `main.py`
  - `infrastructure/`
    - `json_data.py`
    - `json_loan_repository.py`
    - `json_patron_repository.py`
    - `Json/`
      - `Authors.json`
      - `BookItems.json`
      - `Books.json`
      - `Loans.json`
      - `Patrons.json`
  - `tests/`
    - `test_loan_service.py`
    - `test_patron_service.py`

## Key Classes and Interfaces

- **Entities** (`application_core/entities`)
  - `Author`, `Book`, `BookItem`, `Patron`, `Loan`: dataclasses that model the library domain.
- **Enums** (`application_core/enums`)
  - `LoanReturnStatus`, `LoanExtensionStatus`, `MembershipRenewalStatus`: the result of each service operation, with a readable message as the value.
- **Interfaces** (`application_core/interfaces`)
  - `ILoanService`: `return_loan`, `extend_loan`.
  - `IPatronService`: `renew_membership`.
  - `ILoanRepository`: `get_loan`, `update_loan`.
  - `IPatronRepository`: `get_patron`, `search_patrons`, `update_patron`.
- **Services** (`application_core/services`)
  - `LoanService`: returns loans and extends them by 14 days, subject to business rules.
  - `PatronService`: renews memberships for 365 days, subject to business rules.
- **Infrastructure** (`infrastructure`)
  - `JsonData`: loads the JSON files, links the related objects, and saves loans and patrons.
  - `JsonLoanRepository`, `JsonPatronRepository`: repository implementations backed by `JsonData`.
- **Console** (`console`)
  - `ConsoleApp`: a state machine that drives the text interface.
  - `ConsoleState`: the screens of the app.
  - `main.py`: the entry point, which wires the dependencies together.

## Usage

1. Requirements: Python 3.11 or later. No third-party packages are needed.
2. Start the app from the `library` folder:

   ```bash
   cd library
   python console/main.py
   ```

3. Follow the prompts:
   - Enter part of a patron's name to search.
   - Type a number to select a patron or a loan.
   - Type `m` to renew membership, `r` to return a book, `e` to extend a loan, `s` to search again, or `q` to quit.
4. Run the unit tests from the `library` folder:

   ```bash
   python -m unittest tests.test_loan_service tests.test_patron_service
   ```

Note: returning loans and renewing memberships updates the JSON files in `infrastructure/Json/`.

## License

This project is licensed under the MIT License. See the `LICENSE` file in the repository root for details.
