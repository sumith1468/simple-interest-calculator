# simple-interest-calculator
# Simple Interest Calculator

A simple program that calculates simple interest on a principal amount.

## Formula

Simple Interest (SI) = (P × R × T) / 100

- **P** = Principal amount
- **R** = Rate of interest per annum (%)
- **T** = Time period (years)

Total Amount = P + SI

## Example

| Principal | Rate | Time | Simple Interest | Total Amount |
|-----------|------|------|-----------------|--------------|
| 10000 | 5% | 2 years | 1000 | 11000 |

## Sample Code (Python)

```python
p = float(input("Enter principal: "))
r = float(input("Enter rate (%): "))
t = float(input("Enter time (years): "))

si = (p * r * t) / 100
print("Simple Interest =", si)
print("Total Amount =", p + si)
```

## How to Run

1. Install Python 3.
2. Save the code as `interest.py`.
3. Run `python interest.py` and enter the values when prompted.

## Author

<Sumith>