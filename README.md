# BMI Calculator

Simple BMI calculator library for Python.

## Installation

```bash
pip install bmi-calculator-simple
```

## Usage

```python
from bmi_calculator import calculate_bmi, bmi_category

bmi = calculate_bmi(70, 1.75)

print("BMI:", bmi)
print("Category:", bmi_category(bmi))
```