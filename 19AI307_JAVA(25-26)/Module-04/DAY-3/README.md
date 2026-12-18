
# Ex.No:4(C) – COMPOSITION IN JAVA

## QUESTION:
Write a Java program to demonstrate composition by creating an Engine class inside a Car class. The Car class should create and use an Engine object to display its capacity.

## AIM:
To write a Java program to demonstrate composition using the Has-A relationship between Car and Engine classes.

## ALGORITHM:
1. Create a class named Engine.
2. Declare a variable capacity inside the Engine class.
3. Create a constructor to initialize the capacity.
4. Create a class named Car.
5. Declare an Engine object inside the Car class.
6. Create a constructor in Car to initialize the Engine object.
7. Create a display() method to print the engine capacity.
8. Get the engine capacity from the user.
9. Create a Car object and call the display() method.

## PROGRAM:
```
Program to demonstrate Composition in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class Engine {
    int capacity;

    Engine(int capacity) {
        this.capacity = capacity;
    }
}

class Car {
    private Engine engine;

    Car(int capacity) {
        engine = new Engine(capacity);
    }

    void display() {
        System.out.println("Engine capacity: " +
                engine.capacity + " cc");
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int capacity = sc.nextInt();

        Car car = new Car(capacity);
        car.display();
    }
}
```

## OUTPUT:
<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/0f3667fb-eb40-43de-838b-0abb6e1e8b73" />



## RESULT:
Thus, the Java program to demonstrate composition using Car and Engine classes was successfully executed and the output was verified.
