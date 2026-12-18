
# Ex.No:3(E) – INNER CLASS

## QUESTION:
Write a Java program to convert a string to an integer using a wrapper class and perform addition.


<img width="147" height="120" alt="image" src="https://github.com/user-attachments/assets/d8a2359f-5763-42d4-83f4-90f449c47749" />


## AIM:

To write a Java program to convert string values into integer values using the Integer wrapper class and perform addition.

## ALGORITHM:
1. Import the Scanner class.
2. Create a Scanner object to get input from the user.
3. Read two numbers as strings.
4. Convert the strings into integers using Integer.valueOf().
5. Add the two integer values.
6. Display the sum.
7. Stop the program.

## PROGRAM:
```
Program to demonstrate wrapper class in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String str1 = sc.nextLine();
        String str2 = sc.nextLine();

        Integer num1 = Integer.valueOf(str1);
        Integer num2 = Integer.valueOf(str2);

        int sum = num1 + num2;

        System.out.println("Sum = " + sum);
    }
}
```

## OUTPUT:

<img width="550" height="320" alt="image" src="https://github.com/user-attachments/assets/6124bf91-7c09-4eda-96f0-ddb3b6b07f04" />



**RESULT:**
Thus, the Java program to convert strings into integers using the Integer wrapper class and perform addition was successfully executed and the output was verified.
