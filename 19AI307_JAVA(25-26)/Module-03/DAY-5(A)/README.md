
# Ex.No:3(E) – INNER CLASS

## QUESTION:
Write a Java program where the inner class is declared private and accessed through a method in the outer class.


<img width="330" height="95" alt="image" src="https://github.com/user-attachments/assets/8d20fc91-e217-4747-9078-7c6856b7abd3" />



## AIM:
To write a Java program to demonstrate a private inner class and access it through a method of the outer class.

## ALGORITHM:
1. Create an outer class named Outer.
2. Declare a private inner class named Inner.
3. Create a variable to store an integer value inside the inner class.
4. Define a method in the outer class to access the private inner class.
5. Get an integer input from the user.
6. Create the inner class object through the outer class method.
7. Display the stored value.

## PROGRAM:
```
Program to demonstrate private inner class in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class Outer {
    private class Inner {
        int data;

        Inner(int data) {
            this.data = data;
        }

        void display() {
            System.out.println("Data set inside private inner class: " + data);
        }
    }

    void accessInnerClass(int value) {
        Inner obj = new Inner(value);
        obj.display();
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int value = sc.nextInt();

        Outer obj = new Outer();
        obj.accessInnerClass(value);
    }
}
```

## OUTPUT:

<img width="1926" height="816" alt="image" src="https://github.com/user-attachments/assets/466120ca-1dee-41d4-9e4b-0689c5cf4ecd" />


## RESULT:
Thus, the Java program to demonstrate a private inner class accessed through a method in the outer class was successfully executed and the output was verified.

