
# Ex.No:5(E) – MULTITHREADING – SYNCHRONIZATION

## QUESTION:
Maintain two integer variables a and b and read their initial values from the user. Use a synchronized block to swap them and print the swapped values.


<img width="136" height="112" alt="image" src="https://github.com/user-attachments/assets/4f83290a-37dc-4d3b-ac30-05a95bb17d0f" />



## AIM:
To write a Java program to demonstrate synchronization using a synchronized block to swap two integer values.

## ALGORITHM:
1. Import the Scanner class.
2. Create a class to store two integer variables a and b.
3. Read the values of a and b from the user.
4. Create a synchronized method to swap the values.
5. Use a temporary variable to perform the swapping.
6. Create a thread to execute the swap operation.
7. Start the thread and wait for its completion using join().
8. Display the swapped values of a and b.

## PROGRAM:
```
Program to demonstrate Multithreading and Synchronization in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class NumberPair {
    int a, b;

    NumberPair(int a, int b) {
        this.a = a;
        this.b = b;
    }

    void swap() {
        synchronized (this) {
            int temp = a;
            a = b;
            b = temp;
        }
    }
}

class prog {
    public static void main(String[] args)
            throws InterruptedException {

        Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();

        NumberPair pair = new NumberPair(a, b);

        Thread t = new Thread(() -> pair.swap());

        t.start();
        t.join();

        System.out.println("a = " + pair.a);
        System.out.println("b = " + pair.b);
    }
}
```

## OUTPUT:
<img width="360" height="292" alt="image" src="https://github.com/user-attachments/assets/22727213-2fb7-4410-8a4b-723f3383f6f7" />


## RESULT:
Thus, the Java program to demonstrate multithreading synchronization using a synchronized block to swap two integer values was successfully executed and the output was verified.
