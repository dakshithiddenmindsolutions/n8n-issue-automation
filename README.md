# Project Overview

The project provides a basic utility for calculating price discounts.

# File Description

- **`discount.py`**: Contains the core logic for applying percentage-based discounts to a given price.

# Functions and Classes

### Functions

- **`apply_discount(price, percent)`**
  - Calculates the final price after subtracting a specified percentage discount.

# Parameters and Return Values

### `apply_discount(price, percent)`

- **Parameters:**
  - `price` (int, float): The original price to be discounted.
  - `percent` (int, float): The discount percentage to apply (e.g., `10` for 10%).
- **Returns:**
  - (int, float): The calculated final price after the discount is applied.

# Dependencies

- The source code has no external or standard library dependencies.

# Code Usage Examples

```python
from discount import apply_discount

# Apply a 20% discount to a price of 100
final_price = apply_discount(100, 20)
print(final_price)  # Output: 80.0
```

# Important Notes

- The function assumes numerical inputs for both `price` and `percent`.
- No input validation or boundary checking (e.g., negative prices or percentages greater than 100) is implemented in the source code.