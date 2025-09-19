# insurence
🐍 Python Mini Projects

This repository contains two beginner-friendly Python programs:

🎓 Grade Calculator – Checks and displays a student's grade.

🧮 Simple Calculator – Performs basic arithmetic operations.
📂 Project Files
grade.py      # Grade calculator
calculator.py # Simple arithmetic calculator
🎓 Grade Calculator
✅ Features

Takes marks as input.

Prints grade:

🅰️ A for marks ≥ 90

🅱️ B for marks ≥ 80

🅲 C for marks ≥ 70

🆎 D otherwise.
💡 Example
def grade(marks):
    if marks >= 90:
        print("A")
    elif marks >= 80:
        print("B")
    elif marks >= 70:
        print("C")
    else:
        print("D")

grade(78)   # ➡️ Output: C

🧮 Simple Calculator
✅ Features

Performs:

➕ Addition

➖ Subtraction

➗ Division

✖️ Multiplication

💡 Example
def calculator(b, a, opreator):
    if opreator == "+":
        print(b + a)
    elif opreator == "-":
        print(b - a)
    elif opreator == "/":
        print(b / a)
    else:
        print(b * a)

calculator(3, 6, '+')  # ➡️ Output: 9

🚀 How to Run

1️⃣ Install Python 3.
2️⃣ Save the code into .py files.
3️⃣ Run in terminal:

python grade.py
python calculator.py

🤝 Contributing

✨ Feel free to fork this project and add more features (like user input or more operations).

📜 License

🆓 Free to use and share.
