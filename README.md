# Invoice Class

A simple Python class for representing an invoice and calculating the total payable amount.

## Features

- Stores part number, description, quantity, and price per item
- Validates that quantity and price are not negative
- Calculates the total invoice amount
- Prints a formatted invoice summary

## Usage

```python
class Invoice:
    def __init__(self, part_number, part_description, quantity, price_per_item):
        if quantity < 0:
            raise ValueError("Quantity cannot be negative")
        if price_per_item < 0:
            raise ValueError("Price per item cannot be negative")

        self.part_number = part_number
        self.part_description = part_description
        self.quantity = quantity
        self.price_per_item = price_per_item

    def get_invoice_amount(self):
        return self.quantity * self.price_per_item

    def __str__(self):
        return (
            f"Part Number: {self.part_number}\n"
            f"Description: {self.part_description}\n"
            f"Quantity: {self.quantity}\n"
            f"Price per item: ${self.price_per_item:.2f}\n"
            f"Your payable amount is ${self.get_invoice_amount():.2f}"
        )

print("----------------------------------")
h = Invoice("2", "green hammer", 34, 1)
print(h)   


Part Number: 2
Description: green hammer
Quantity: 34
Price per item: $1.00
Your payable amount is $34.00


