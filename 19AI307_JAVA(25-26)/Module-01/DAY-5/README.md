# Ex.No:1(E) STRINGS AND MATH FUNCTION

## QUESTION:
Write a Java Write a Java program to reverse a given string.


<img width="256" height="87" alt="image" src="https://github.com/user-attachments/assets/6c928102-d069-4ea2-b49b-eb94da600518" />


## AIM:
To write a Java program to reverse a given string using string methods and display the reversed string.


## ALGORITHM :
1. Start the program.
2. Import the Scanner class.
3. Create a Scanner object to get input from the user.
4. Declare a String variable to store the input string.
5. Read the string from the user.
6. Initialize an empty string to store the reversed string.
7. Use a for loop to traverse the string from the last character to the first character.
8. Append each character to the reversed string.
9. Display the reversed string.
10. Close the Scanner object.
11. Stop the program.


## PROGRAM:
 ```
Program to implement Strings and Math Functions using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String str = sc.nextLine();
        String reversed = "";

        for (int i = str.length() - 1; i >= 0; i--) {
            reversed = reversed + str.charAt(i);
        }

        System.out.println("Reversed string: " + reversed);

        sc.close();
    }
}

```






## OUTPUT:
<img width="536" height="261" alt="image" src="https://github.com/user-attachments/assets/515e5fa2-4267-465d-960f-6c494a6018f1" />



## RESULT:
Thus, the Java program to reverse a given string was successfully executed and the output was verified.

