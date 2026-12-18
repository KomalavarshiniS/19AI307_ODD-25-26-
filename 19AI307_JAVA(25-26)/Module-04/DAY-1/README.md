
# Ex.No:4(A) – EXCEPTION HANDLING

## QUESTION:
You wrote a program that stores some input strings into a String array and prints each string in uppercase.
However, you're getting a NullPointerException.
What should you check in your array before calling .toUpperCase() on a element?

## AIM:
To write a Java program to handle NullPointerException by checking null values before accessing string methods.

## ALGORITHM:
1. Import the Scanner class.
2. Create a String array.
3. Get a string input from the user.
4. Check whether the input is "null".
5. Store null or the given string in the array.
6. Check whether the array element is null.
7. If null, print "Null element".
8. Otherwise, convert the string into uppercase using toUpperCase().
9. Display the result.

## PROGRAM:
```
Program to demonstrate NullPointerException handling in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String[] arr = new String[1];

        String input = sc.nextLine();

        if (input.equalsIgnoreCase("null")) {
            arr[0] = null;
        } else {
            arr[0] = input;
        }

        for (String str : arr) {
            if (str == null) {
                System.out.println("Null element");
            } else {
                System.out.println(str.toUpperCase());
            }
        }
    }
}
```

## OUTPUT:

<img width="558" height="270" alt="image" src="https://github.com/user-attachments/assets/13a55ce7-d203-46c2-9e0e-28fd272428c9" />


**RESULT:**
Thus, the Java program to handle NullPointerException by checking null values before calling the toUpperCase() method was successfully executed and the output was verified.
