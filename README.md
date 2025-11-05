# Task-2-CS0045-victorino
Program Title
SimpleCalculator
Program Overview
- This program implements a basic calculator system where the user inputs two numbers and the program outputs a calculated result based on their relationship. Specifically, if the first input is greater than the second, the numbers are added; otherwise, the difference is calculated. The program is coded in Java using standard libraries for input handling and output display.
Design Overview
⦁	Programming Language: Java
⦁	Used Libraries: java.util.Scanner for user input
⦁	Implementation Environment: Any Java IDE or command-line Java runtime
⦁	Flow Description: The user is prompted for two integer inputs; a conditional operation is performed, and the result is displayed. The main logic is contained in a single class, with descriptive variable names and comments for clarity.
Testing & Debugging
⦁	Testing Approach: Manual entry of test cases via console input to verify correct output for various inputs.
Debugging Example:
⦁	Input 1: 6, Input 2: 3 → Output: 9 (addition since 6 > 3)
⦁	Input 1: 2, Input 2: 9 → Output: 7 (subtraction since 2 < 9)
⦁	Incorrect result example: If incorrect values are entered, the error is due to user input (non-integer) or logic flaw, which can be traced via printed output and step-by-step code inspection.

Conclusion
The code is documented to show variable purposes, major logic steps, decision points, and includes program header comments.

// Import scanner for user input
import java.util.Scanner;
 
public class SimpleCalculator {
    public static void main(String[] args) {
        // Create scanner object for reading input
        Scanner scanner = new Scanner(System.in);
 
        // Prompt user to enter the first integer value
        System.out.print("Enter first number: ");
        int firstNumber = scanner.nextInt();
 
        // Prompt user to enter the second integer value
        System.out.print("Enter second number: ");
        int secondNumber = scanner.nextInt();
 
        // Perform addition operation based on a condition
        int result;
        if (firstNumber > secondNumber) {
            result = firstNumber + secondNumber; // Add the two numbers if first is greater
        } else {
            result = secondNumber - firstNumber; // Else, subtract first from second
        }
 
        // Display the computation result
        System.out.println("Result: " + result);
 
        // Close the scanner to avoid resource leak
        scanner.close();
    }
}

