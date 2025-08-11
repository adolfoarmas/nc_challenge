# Payment Services API

A simplified REST API for managing and processing bill payments, built with Django and Django REST Framework.

## About The Project

This project provides a backend service for a payment provider. It allows you to manage bills (Payables) and record payments (Transactions) through a set of RESTful API endpoints. You can list outstanding bills, create new ones, record payments, and get summaries of transaction history.

### Built With

*   [Python](https://www.python.org/)
*   [Django](https://www.djangoproject.com/)
*   [Django REST Framework](https://www.django-rest-framework.org/)

## Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

*   Python 3.10

### Installation

1.  **Clone the repository:**
    ```sh
    git clone https://github.com/your_username/your_repository.git
    cd your_repository
    ```

2.  **Create and activate a virtual environment:**

    For Windows:
    ```sh
    python -m venv env
    .\env\Scripts\activate
    ```

    For macOS/Linux:
    ```sh
    python3 -m venv env
    source env/bin/activate
    ```

3.  **Install the dependencies:**
    ```sh
    pip install -r requirements.txt
    ```

4.  **Apply database migrations:**
    ```sh
    python manage.py migrate
    ```

5.  **Run the development server:**
    ```sh
    python manage.py runserver
    ```
    The API will be available at `http://127.0.0.1:8000/`.

6.  **(Optional) Create a superuser:**
    To access the Django admin interface, you can create a superuser:
    ```sh
    python manage.py createsuperuser
    ```
    You can then access the admin panel at `http://127.0.0.1:8000/admin/`.

## Features

*   List pending bills (payables).
*   Filter payables by service type.
*   Create new payables.
*   List all payment transactions.
*   Summarize transactions over a specific date range.
*   Record new payment transactions.

## API Endpoints

The API provides two main resources: `/payables/` and `/transactions/`.

### Payables (`/payables/`)

This endpoint allows you to manage bills.

#### `GET /payables/`

Returns a list of all payables with a "Pending" status (`payment_status='PG'`), ordered by their due date.

*   **Query Parameters:**
    *   `service_type` (string, optional): Filters the results by the type of service. For example: `?service_type=COM`.

*   **Success Response (200 OK):**
    ```json
    [
        {
            "bar_code": "123456789012",
            "service_type": "Luz",
            "due_date": "2022-07-07",
            "service_cost": "2000.00"
        },
        {
            "bar_code": "123456789019",
            "service_type": "COM",
            "due_date": "2022-07-05",
            "service_cost": "60.50"
        }
    ]
    ```

#### `POST /payables/`

Creates a new payable.

*   **Request Body:**
    ```json
    {
        "bar_code": "123456789016",
        "service_type": "COM",
        "service_description": "Internet Service June",
        "due_date": "2022-07-05",
        "service_cost": "60.5",
        "payment_status": "PG"
    }
    ```
    *Note: `bar_code` must be unique.*

*   **Success Response (200 OK):**
    The newly created payable object.

### Transactions (`/transactions/`)

This endpoint allows you to manage payments.

#### `GET /transactions/`

Returns a list of all payment transactions, ordered by transaction ID.

*   **Query Parameters:**
    *   `date_min` (date, required if `date_max` is present): The start date for the summary (format: `YYYY-MM-DD`).
    *   `date_max` (date, required if `date_min` is present): The end date for the summary (format: `YYYY-MM-DD`).

    If `date_min` and `date_max` are provided, the endpoint returns a daily summary of transactions within that range, including the total amount and count of transactions for each day.

*   **Success Response (200 OK) - Standard:**
    ```json
    [
        {
            "transaction_id": 3,
            "payment_method": "DC",
            "card_number": "5572883244125700",
            "payment_ammount": "200.00",
            "payment_date": "2022-03-18",
            "bar_code": "123456789017"
        }
    ]
    ```

*   **Success Response (200 OK) - Date Range Summary:**
    ```json
    [
        {
            "payment_date": "2022-06-18",
            "sum_payment_ammount": "4956.45",
            "total_transaction_ids": 2
        }
    ]
    ```

#### `POST /transactions/`

Creates a new transaction to pay for an existing bill.

*   **Important:** A `Payable` with the corresponding `bar_code` must already exist. Creating a `Transaction` does not automatically update the `payment_status` of the associated `Payable`. You must handle this logic separately if required.

*   **Request Body:**
    ```json
    {
        "bar_code": "123456789016",
        "payment_method": "DC",
        "card_number": "5572883244125698",
        "payment_ammount": "3956.45",
        "payment_date": "2022-06-18"
    }
    ```

*   **Success Response (200 OK):**
    The newly created transaction object.

## Project Structure

```
.
├── api_project/      # Main Django project directory
│   ├── api_app/      # Handles the API views and serializers
│   ├── base_app/     # Contains the core models (Payable, Transaction)
│   └── api_project/  # Project-level settings and configuration
├── db.sqlite3
├── manage.py
└── requirements.txt
```

## Testing

There are currently no automated tests for this project.

You can add tests in `base_app/tests.py`. To run tests, use the following command:
```sh
python manage.py test
```
