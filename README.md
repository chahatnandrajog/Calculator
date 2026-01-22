# Java Swing Calculator

A desktop calculator application built using Java Swing, featuring an IOS inspired UI.  
This project demonstrates GUI programming, event handling, and basic expression evaluation in Java.

---

## Features

- Clean calculator interface with custom colors and layout  
- Basic arithmetic operations:  
  - Addition  
  - Subtraction  
  - Multiplication  
  - Division  
- Additional operations:  
  - Square root (√)  
  - Percentage (%)  
  - Sign toggle (+/-)  
- Decimal input support  
- AC (All Clear) button  
- Prevents multiple decimal points in a number  
- Removes trailing `.0` for clean integer display  

---

## Technologies Used

- Java  
- Java Swing (GUI)  
- AWT Event Handling  

---

## How It Works

- The program stores:
  - `A` → first operand  
  - `operator` → selected operation  
  - `B` → second operand  

- When `=` is pressed:
  - Converts stored strings to doubles  
  - Performs the selected operation  
  - Displays the formatted result  

- A helper function removes unnecessary `.0` decimals for clean output.

---

## Running the Program

### Requirements
- Java JDK 8 or higher

### Steps

1. Clone the repository: https://github.com/your-username/your-repo-name.git
2.  Navigate into the project folder: cd your-repo-name
3.  Compile: javac Calculator.java
4.  Run: java Calculator

---

## Project Structure
Calculator.java
README.md

---

## Future Improvements

- Keyboard input support  
- Chained operations (e.g., 2 + 3 × 4)  
- Error handling for division by zero  
- Memory functions (M+, M-, MR)  
- Dark/light mode toggle  
