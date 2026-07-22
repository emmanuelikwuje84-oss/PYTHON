#  Continuous Command-Line Calculator

A beginner-friendly Python program that performs basic mathematical operations inside your terminal. It uses a continuous loop, meaning it stays open and lets you perform multiple calculations until you explicitly choose to exit.

##  Features

*   **Continuous Loop:** The program keeps running so you do not have to restart it after every calculation.
*   **Four Basic Operations:** Supports addition, subtraction, multiplication, and division.
*   **Safety Check:** Includes an error check that prevents the program from crashing if you accidentally try to divide by zero.
*   **Easy Exit:** A dedicated menu option lets you close the program safely whenever you are done.

##  Built With

*   **Language:** Python 3
*   **Core Concepts Used:** 
    *   `while True` loops (for keeping the program running)
    *   `if / elif / else` statements (for making decisions based on user input)
    *   `float()` conversion (to allow decimal numbers like `5.5`)
       
##  How it Works (For Beginners)

When you run the program, it walks you through three easy steps:

1.  **Choose your math operation:** Type a number from `1` to `4` to pick your operation, or `5` to quit.
2.  **Enter your numbers:** The program will ask you for your first number, then your second number.
3.  **See your answer:** It calculates the result, prints it on your screen, and immediately brings you back to the main menu for your next calculation.
