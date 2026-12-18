# Ex.No:1(E) STRINGS AND MATH FUNCTION

## QUESTION:
Write a Java program to reverse a given string.


<img width="329" height="122" alt="image" src="https://github.com/user-attachments/assets/3e6af895-45c7-4a26-a1f1-3fe1d863f252" />

## AIM:
To write a Java program to reverse a given string.



## ALGORITHM :
1. Start the program.
2. Read a string word from the user.
3. Reverse the string using StringBuilder
4. Store the reversed string in the variable reversed
5. Display the reversed string and stop the program.



## PROGRAM:
 ```
/*
Program to implement a Strings and Math Function using Java
Developed by: KOMALAVARSHINI.S
RegisterNumber: 212224230133
*/
```

## SOURCE CODE:
```
import java.util.*;
import java.lang.String;
public class main{
    public static void main(String[] args){
        Scanner input = new Scanner(System.in);
        String word = input.next();
        String reversed = new StringBuilder(word).reverse().toString();
        System.out.println("Reversed string: "+reversed);
    }
}
```






## OUTPUT:
<img width="647" height="182" alt="image" src="https://github.com/user-attachments/assets/75041b76-ad85-4320-be6e-566bbc44c90f" />



## RESULT:
Hence, the Java program for reversing a given string was executed successfully and the reversed string was displayed.

