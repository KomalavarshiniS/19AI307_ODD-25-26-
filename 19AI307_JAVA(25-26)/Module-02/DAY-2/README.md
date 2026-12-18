
# Ex.No:2(B) – METHODS

## QUESTION:
Write a method void modifyValue(int num) that tries to modify the passed value(add passed value with 10) and print "Inside method: "+num . 

Show in main() that the original value does not change.

After calling modifyValue(int num) method in main , print the "Outside method: "+num


<img width="218" height="118" alt="image" src="https://github.com/user-attachments/assets/7460959b-6c80-40f9-baae-2f242f1a04fa" />



## AIM:
To write a Java program to demonstrate methods and understand that Java passes primitive values by value.

## ALGORITHM:
1. Start the program.
2. Create a class named prog.
3. Define a method modifyValue(int num).
4. Add 10 to num inside the method.
5. Print the modified value.
6. In the main() method, read an integer from the user.
7. Call modifyValue() by passing the integer.
8. Print the original value outside the method.
9. Stop the program.

## PROGRAM:
```
Program to demonstrate Methods using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class prog {

    void modifyValue(int num) {
        num = num + 10;
        System.out.println("Inside method: " + num);
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        int num = scanner.nextInt();

        prog obj = new prog();
        obj.modifyValue(num);

        System.out.println("Outside method: " + num);

        scanner.close();
    }
}
```

## OUTPUT:
<img width="522" height="215" alt="image" src="https://github.com/user-attachments/assets/2f17b47c-a5c5-4d7a-a1d9-6ddcb35088c4" />

## RESULT:
Thus, the Java program to demonstrate pass-by-value using a method was successfully executed and the output was verified.
