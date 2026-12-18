
# Ex.No:2(E) – ACCESS MODIFIERS

## QUESTION:
Create a class Student with variables name and rollNumber. Create a method setDetails(String name, int rollNumber) and display them.


<img width="237" height="127" alt="image" src="https://github.com/user-attachments/assets/39f5b50d-c85e-4063-a15f-1e43f6c028a5" />


## AIM:
To write a Java program to demonstrate access modifiers and methods by setting and displaying student details.

## ALGORITHM:
1. Start the program.
2. Create a class named Student.
3. Declare two variables: name and rollNumber.
4. Create a method setDetails() to assign values.
5. Create a method display() to print student details.
6. Create an object of the Student class in the main() method.
7. Read name and roll number from the user.
8. Call setDetails() and display().
9. Stop the program.

## PROGRAM:
```
Program to demonstrate Access Modifiers using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class Student {
    String name;
    int rollNumber;

    void setDetails(String name, int rollNumber) {
        this.name = name;
        this.rollNumber = rollNumber;
    }

    void display() {
        System.out.println("Name: " + name);
        System.out.println("Roll Number: " + rollNumber);
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Student s = new Student();

        String name = sc.nextLine();
        int rollNumber = sc.nextInt();

        s.setDetails(name, rollNumber);
        s.display();

        sc.close();
    }
}
```

## OUTPUT:

<img width="515" height="283" alt="image" src="https://github.com/user-attachments/assets/22266297-5cc0-4bf0-a4c8-af810ddf61cf" />


## RESULT:
Thus, the Java program to demonstrate methods and access modifiers using a Student class was successfully executed and the output was verified.
