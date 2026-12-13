# Book Contracts - Many-to-Many Relationships

A Python object-oriented application that models a many-to-many relationship between `Book` and `Author` instances using a `Contract` intermediary class.

## Project Structure

```text
├── lib/
│   ├── testing/          # Pytest test suites
│   └── many_to_many.py   # Book, Author, and Contract classes
├── Pipfile
├── Pipfile.lock
├── pytest.ini
└── README.md
```

## Features & Models

* **`Book`**: Manages book titles (`str`), tracks all created book instances, and retrieves associated contracts and authors.
* **`Author`**: Manages author names (`str`), tracks all author instances, signs new contracts with books, retrieves associated books and contracts, and calculates total royalties earned.
* **`Contract`**: Acts as the join model linking an `Author` and a `Book` with a contract `date` (`str`) and `royalties` (`int`), enforcing strict type validation on all attributes and filtering contracts by date.

## Setup & Running Tests

1. **Install dependencies:**
   ```bash
   pipenv install
   ```

2. **Run the test suite:**
   ```bash
   pipenv run pytest
   ```

## Test Results

![Passing Pytest Results](Screenshot.png)