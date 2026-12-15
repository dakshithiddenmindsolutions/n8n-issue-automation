# Project Overview

The project provides a basic utility for calculating price discounts.

# File Description

- **`discount.py`**: Contains the core logic for applying a percentage-based discount to a given price.

# Functions and Classes

## Functions

- **`apply_discount(price, percent)`**: Calculates the final price after subtracting a specified percentage discount from the original price.

# Parameters and Return Values

## `apply_discount(price, percent)`

### Parameters
- **`price`** (int/float): The original price to be discounted.
- **`percent`** (int/float): The discount percentage to apply.

### Return Values
- **`float` or `int`**: Returns the resulting price after the discount is applied (matching the numeric type behavior of the inputs).

# Dependencies

The code relies solely on built-in Python functionality and requires no external dependencies.

# Code Usage Examples

```python
from discount import apply_discount

# Apply a 20% discount to a price of 100
final_price = apply_discount(100, 20)
print(final_price)  # Output: 80.0
```

# Important Notes

- The function assumes standard numerical inputs for both `price` and `percent`. Passing invalid types will result in a `TypeError`.