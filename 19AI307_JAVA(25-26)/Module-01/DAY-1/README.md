# Ex.No:1(A) INTRODUCTION TO JAVA PROGRAMMING, DATA TYPES, VARIABLES AND OPERATORS

## QUESTION:
Lovely is learning java basics, can you teach her the different types of datatypes in java? Write a program that uses all datatypes and print them all.
<img width="950" height="361" alt="image" src="https://github.com/user-attachments/assets/4a07312f-b3e8-4d10-a714-d479bb18141d" />


## AIM:

To write a Java program to demonstrate different data types and variables by accepting values from the user and displaying them using output statements.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to get input from the user.
3. Create a Scanner object.
4. Declare variables using different data types such as byte, short, int, long, float, double, boolean, char and String.
5. Get the values from the user.
6. Display all the values using System.out.println().
7. Close the Scanner object.
8. Stop the program.

## PROGRAM:
 ```
Program to implement variables and Operators using Java
Developed by: KOMALAVARSHINI.S 
RegisterNumber: 212224230133 
```

## Sourcecode.java:


```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        byte byteValue = scanner.nextByte();
        short shortValue = scanner.nextShort();
        int intValue = scanner.nextInt();
        long longValue = scanner.nextLong();
        float floatValue = scanner.nextFloat();
        double doubleValue = scanner.nextDouble();
        boolean booleanValue = scanner.nextBoolean();
        char charValue = scanner.next().charAt(0);
        scanner.nextLine(); // Clear the buffer
        String stringValue = scanner.nextLine();

        System.out.println("Hey Lovely, let's print all types of data received from user using different data types");
        System.out.println("This is byte datatype " + byteValue);
        System.out.println("This is short datatype " + shortValue);
        System.out.println("This is int datatype " + intValue);
        System.out.println("This is long datatype " + longValue);
        System.out.println("This is float datatype " + floatValue);
        System.out.println("This is double datatype " + doubleValue);
        System.out.println("This is boolean datatype " + booleanValue);
        System.out.println("This is char datatype " + charValue);
        System.out.println("This is string datatype " + stringValue);

        scanner.close();
    }
}


```



## OUTPUT:

<img width="1358" height="508" alt="image" src="https://github.com/user-attachments/assets/2ee7b09a-a9ca-4764-8de6-3ff5c7052a12" />



## RESULT:
Thus, the Java program to demonstrate different data types and variables was successfully executed and the output was verified.
