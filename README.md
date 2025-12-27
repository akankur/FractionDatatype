# Fraction DataType in Python

## 📖 Description
This project implements a **custom Fraction data type in Python** without using the built-in `fractions` module.  
It supports basic arithmetic operations and demonstrates object-oriented programming concepts.

This project is useful for understanding:
- Class design
- Operator overloading
- Data abstraction
- Mathematical logic in Python

---

## 🚀 Features
- Create fractions using numerator and denominator
- Simplifies fractions automatically
- Supports:
  - Addition
  - Subtraction
  - Multiplication
  - Division
- Displays fraction in readable form

---

## 🧠 Concepts Used
- Python Classes & Objects
- `__init__()` constructor
- Operator overloading (`__add__`, `__sub__`, etc.)
- GCD for fraction simplification
- Modular programming

---

## 📂 Project Structure
```
fraction-datatype/
├── fractiondatatype.py
├── main.py
└── README.md
```

---

## ▶️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/your-username/fraction-datatype.git
```

2. Navigate to the project folder:
```bash
cd fraction-datatype
```

3. Run the program:
```bash
python main.py
```

---

## 🧪 Example Usage

```python
from fractiondatatype import Fraction

f1 = Fraction(2, 3)
f2 = Fraction(3, 4)

print(f1 + f2)   # Output: 17/12
print(f1 - f2)   # Output: -1/12
print(f1 * f2)   # Output: 1/2
print(f1 / f2)   # Output: 8/9
```

---

## 🔮 Future Improvements
- Comparison operators (`==`, `<`, `>`)
- Conversion to float
- Error handling for zero denominator
- Unit tests

---

## 👨‍💻 Author
**Ankur Kaushik**  
B.E. & M.Tech in Computer Science  
Aspiring Software Developer
