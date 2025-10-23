# Python Coding Standards - 5 Essential Rules

## Rule 1: Class Names Must Use PascalCase
All classes MUST use PascalCase and describe business purpose.
✅ CORRECT: `PaymentProcessor`, `UserValidator`, `OrderService`
❌ WRONG: `payment_processor`, `uservalidator`, `order_service`

## Rule 2: Function Names Must Use snake_case with Verb Prefix
Functions MUST use lowercase with underscores and start with action verbs.
✅ CORRECT: `process_payment()`, `validate_email()`, `get_user_by_id()`
❌ WRONG: `ProcessPayment()`, `payment()`, `user()`

## Rule 3: Constants Must Use UPPER_SNAKE_CASE
All constants MUST be uppercase with underscores.
✅ CORRECT: `MAX_RETRY_COUNT = 3`, `DEFAULT_TIMEOUT = 30`
❌ WRONG: `maxRetryCount = 3`, `default_timeout = 30`

## Rule 4: All Functions Must Have Type Hints
Every function MUST have parameter types and return type specified.
✅ CORRECT:
```python
def calculate_total(amount: float, tax: float) -> float:
    return amount + tax
```
❌ WRONG:
```python
def calculate_total(amount, tax):
    return amount + tax
```

## Rule 5: All Functions Must Have Docstrings
Public functions MUST have docstrings explaining purpose, parameters, and returns.
✅ CORRECT:
```python
def process_payment(order_id: str, amount: float) -> str:
    """Process a payment transaction.
    
    Args:
        order_id: Unique order identifier.
        amount: Payment amount in USD.
    
    Returns:
        Transaction confirmation ID.
    """
    pass
```
❌ WRONG:
```python
def process_payment(order_id: str, amount: float) -> str:
    pass
```

