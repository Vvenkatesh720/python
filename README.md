# python
# Hard-coded variables
tax_rate = 0.15
product_price = 100.0
quantity = 2

# Calculate total cost
subtotal = product_price * quantity
tax = subtotal * tax_rate
total = subtotal + tax

# Print result
print(f"Subtotal: ${subtotal}")
print(f"Tax: ${tax}")
print(f"Total: ${total}")

