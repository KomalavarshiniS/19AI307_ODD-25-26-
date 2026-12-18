
# Ex.No:2(D) – VARIABLE SCOPE AND CONSTRUCTOR

## QUESTION:
Write a program to demonstrate the use of a default constructor and display a message from it.


<img width="297" height="97" alt="image" src="https://github.com/user-attachments/assets/ef8b0010-eee9-47ae-9cca-516bdadffc87" />



## AIM:
To write a Java program to demonstrate a default constructor and display a welcome message when an object is created.

## ALGORITHM:
1. Start the program.
2. Create a class named Welcome.
3. Define a default constructor inside the class.
4. Read the name from the user.
5. Display the welcome message from the constructor.
6. Create an object of the Welcome class by passing the name.
7. Stop the program.

## PROGRAM:
```
Program to demonstrate Default Constructor using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class Welcome {
    Welcome(String name) {
        System.out.println("Welcome, " + name + "! This is the default constructor.");
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String name = sc.nextLine();

        Welcome obj = new Welcome(name);

        sc.close();
    }
}
```

## OUTPUT:
<img width="522" height="248" alt="image" src="https://github.com/user-attachments/assets/79128e70-22e4-4298-a255-8f9bffd2ccbb" />


## RESULT:
Thus, the Java program to demonstrate a constructor and display a welcome message was successfully executed and the output was verified.

