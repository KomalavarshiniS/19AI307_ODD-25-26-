# Ex.No:1(C) LOOPING STATEMENT

## QUESTION:
Write a Java program that prompts the user to enter a non-negative integer and then calculates and displays the factorial of the given number.

Use a for loop to perform the calculation.

Make sure to handle the case when the user enters 0.

Display the result in a clear and user-friendly way.


<img width="247" height="106" alt="image" src="https://github.com/user-attachments/assets/62736d8b-f685-44b8-80e6-b1a71f457e88" />


## AIM:

To write a Java program to calculate the factorial of a given non-negative integer using a for loop.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class.
3. Create a Scanner object.
4. Declare integer variables to store the number and factorial.
5. Get a non-negative integer from the user.
6. Initialize factorial to 1.
7. Use a for loop from 1 to the given number.
8. Multiply the factorial by each number in the loop.
9. Display the factorial result.
10. Close the Scanner object.
11. Stop the program.



## PROGRAM:
 ```
Program to implement Looping Statements using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133 
```

## SOURCE CODE:
```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        long fact = 1;

        for (int i = 1; i <= n; i++) {
            fact = fact * i;
        }

        System.out.println("Factorial of " + n + " is: " + fact);

        sc.close();
    }
}

```




## OUTPUT:

<img width="540" height="225" alt="image" src="https://github.com/user-attachments/assets/87e59e94-7f34-41e3-a678-175ad9951859" />


## RESULT:
Thus, the Java program to calculate the factorial of a given number using a for loop was successfully executed and the output was verified.
