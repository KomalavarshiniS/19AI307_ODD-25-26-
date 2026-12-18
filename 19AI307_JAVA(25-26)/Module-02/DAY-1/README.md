# Ex.No:2(A) CLASS AND OBJECT

## QUESTION:
Create a class Course with attributes code, title, credits.

<img width="403" height="120" alt="image" src="https://github.com/user-attachments/assets/be03df22-daf0-41bc-a6c8-e2d3ad459c5d" />




## AIM:
To write a Java program to create and display details of two courses using objects.

## ALGORITHM :
Start the program.
Create a class Course with attributes code, title, and credits.
Create two Course objects and read their details from the user.
Store the input values in the respective object attributes.
Display the details of both courses and stop the program.
## PROGRAM:
```
Program to implement a Class and Objects using Java
Developed by: INDHUMATHI L
RegisterNumber: 212224220037
```
## SOURCE CODE:
```
import java.util.Scanner;
class Course{
    String code;
    String title;
    int credits;
}

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Course c1 = new Course();
        c1.code = sc.next();
        c1.title = sc.next();
        c1.credits = sc.nextInt();

        Course c2 = new Course();
        c2.code = sc.next();
        c2.title = sc.next();
        c2.credits = sc.nextInt();

        System.out.println(c1.code + " | " + c1.title + " | " + c1.credits + " credits");
        System.out.println(c2.code + " | " + c2.title + " | " + c2.credits + " credits");

        sc.close();
    }
}
```
## OUTPUT:
<img width="772" height="189" alt="image" src="https://github.com/user-attachments/assets/61b4ac29-ae14-4990-9647-1d0a16c846b4" />



## RESULT:
Hence, the Java program for creating and displaying the details of two course objects was executed successfully and the output was displayed.




