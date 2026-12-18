# Ex.No:1(B) CONDITIONAL STATEMENT

## QUESTION:
In a magical building, an elevator behaves oddly:

If the floor number is divisible by 3 and 5, it says "Skipped".

If the floor number is divisible by 3 only, it says "Beware!".

If the floor number is divisible by 5 only, it says "Blessings!".

Otherwise, it announces the floor number - print - "Floor {number}" .

Write a Java program to simulate this elevator logic for a given floor number.

<img width="152" height="92" alt="image" src="https://github.com/user-attachments/assets/8405e822-b0e4-4c4a-bd36-c23b91a7fda5" />


## AIM:
To write a Java program to demonstrate conditional statements using if, else if and else to check divisibility of a given floor number.



## ALGORITHM :
1. Start the program.
2. Import the Scanner class.
3. Create a Scanner object to get input from the user.
4. Declare an integer variable to store the floor number.
5. Read the floor number from the user.
6. Check whether the number is divisible by both 3 and 5.
7. If true, print "Skipped".
8. Otherwise, check whether the number is divisible by 3 and print "Beware!".
9. Otherwise, check whether the number is divisible by 5 and print "Blessings!".
10. If none of the conditions are true, print "Floor" followed by the floor number.
11. Close the Scanner object.
12. Stop the program


## PROGRAM:
 ```

Program to implement CONDITIONAL STATEMENT using Java
Developed by: KOMALAVARSHINI.S
RegisterNumber: 212224230133 

```

## SOURCE CODE:


```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        int floor = scanner.nextInt();
        
        if (floor % 3 == 0 && floor % 5 == 0) {
            System.out.println("Skipped");
        } else if (floor % 3 == 0) {
            System.out.println("Beware!");
        } else if (floor % 5 == 0) {
            System.out.println("Blessings!");
        } else {
            System.out.println("Floor " + floor);
        }
        
        scanner.close();
    }
}

```




## OUTPUT:


<img width="550" height="262" alt="image" src="https://github.com/user-attachments/assets/b4297718-ec8a-4887-b1b7-21b7f882713d" />

## RESULT:
Thus, the Java program to implement conditional statements using if, else if and else was successfully executed and the output was verified.
