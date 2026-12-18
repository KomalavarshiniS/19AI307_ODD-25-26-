
# Ex.No:5(D) – THREAD PRIORITY

## QUESTION:
Write a java program for set the priority and name of the current thread.

Note : Read the threadname from the User

Set the Priority as 2.

<img width="272" height="147" alt="image" src="https://github.com/user-attachments/assets/de9996d8-e4b9-4e29-927b-8a321e9d64ba" />


## AIM:
To write a Java program to set and display the name and priority of the current thread.

## ALGORITHM:
1. Import the Scanner class.
2. Create a Scanner object to read the thread name.
3. Get the current thread using Thread.currentThread().
4. Set the thread name using setName().
5. Set the priority as 2 using setPriority().
6. Display the thread priority.
7. Display the thread name.
8. Display the current thread details.

## PROGRAM:
```
Program to demonstrate Thread Priority in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String name = sc.nextLine();

        Thread t = Thread.currentThread();

        t.setName(name);
        t.setPriority(2);

        System.out.println("Priority of Thread: " +
                t.getPriority());

        System.out.println("Name of Thread: " +
                t.getName());

        System.out.println(t);
    }
}
```

## OUTPUT:

<img width="501" height="237" alt="image" src="https://github.com/user-attachments/assets/fa22d3c3-0632-4fcf-bb4d-8b9e51c6bcf9" />


## RESULT:
Thus, the Java program to set and display the name and priority of the current thread was successfully executed and the output was verified.
