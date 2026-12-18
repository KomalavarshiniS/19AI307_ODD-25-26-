
# Ex.No:4(B) – IMPLEMENT SOLID PRINCIPLES IN JAVA PROGRAM

## QUESTION:
At an international airport, only one Radar Control Tower exists. Create a Java program using the Singleton pattern to ensure that all incoming flights communicate with the same tower. Register each flight and display the total number of flights.


<img width="462" height="160" alt="image" src="https://github.com/user-attachments/assets/e40d8465-4277-4892-8280-db05b2eec0c3" />



## AIM:
To write a Java program to implement the Singleton design pattern and maintain a single instance of the Radar Control Tower.

## ALGORITHM:
1. Create a class named RadarControlTower.
2. Declare a private static object of the class.
3. Create a private constructor.
4. Create a static method getInstance() to return the single object.
5. Create a method to register incoming flights.
6. Increase the flight count whenever a flight registers.
7. Read the number of flights and their names.
8. Display each flight name and the total flight count.

## PROGRAM:
```
Program to implement Singleton design pattern in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class RadarControlTower {
    private static RadarControlTower instance;
    private int count = 0;

    private RadarControlTower() {
    }

    public static RadarControlTower getInstance() {
        if (instance == null) {
            instance = new RadarControlTower();
        }
        return instance;
    }

    void registerFlight(String flightName) {
        count++;
        System.out.println(flightName +
            " registered with Radar Control Tower. Total Flights: " + count);
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        sc.nextLine();

        RadarControlTower tower = RadarControlTower.getInstance();

        for (int i = 0; i < n; i++) {
            String flightName = sc.nextLine();
            tower.registerFlight(flightName);
        }
    }
}
```

## OUTPUT:

<img width="1161" height="255" alt="image" src="https://github.com/user-attachments/assets/9c7b6e96-c731-41fe-9ac4-7750aff5cd9a" />

## RESULT:
Thus, the Java program to implement the Singleton design pattern using a Radar Control Tower was successfully executed and the output was verified.
