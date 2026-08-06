# Personal Data Collector (Python)

## 📌 Description
This Python program collects basic personal information from the user and displays the entered data along with:
- Data type of each input
- Memory address of each variable using `id()`
- Approximate birth year calculated from the entered age

---

## 🚀 Features
- Takes user input for:
  - Name
  - Age
  - Height (in meters)
  - Favourite Number
- Displays:
  - Value of each input
  - Data type (`str`, `int`, `float`)
  - Memory address using `id()`
- Calculates the approximate birth year.
- Prints a thank-you message before exiting.

---

## 💻 Sample Output

```text
Enter your name: mansi
Enter your age: 19
Enter your height in meters: 165
Enter your favourite number: 7

Thank you! Here is the information we collected!

Name: mansi (type: <class 'str'>, Memory Address: 2478894743888)
Age: 19 (type: <class 'int'>, Memory Address: 140721172227560)
Height: 165.0 (type: <class 'float'>, Memory Address: 2478869775184)
Number: 7 (type: <class 'int'>, Memory Address: 140721172227176)

Your birth year is approximately: 2007 (based on your age of 19)

Thank you for using the Personal Data Collector.
Goodbye!
```

---

## 📚 Concepts Used
- `input()`
- Type casting (`int()`, `float()`)
- Variables
- `type()` function
- `id()` function
- Formatted strings (`f-strings`)
- Basic arithmetic operations

---

## ▶️ How to Run

1. Save the program as `personal_data_collector.py`.
2. Open a terminal in the project folder.
3. Run:

```bash
python personal_data_collector.py
```

4. Enter the required details when prompted.

---

## 🛠 Technologies Used
- Python 3.x

---

## 👩‍💻 Author
**Mansi Tanwar**
