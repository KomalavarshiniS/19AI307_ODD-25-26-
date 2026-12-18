
# Ex.No:3(B) – POLYMORPHISM

## QUESTION:
Write a Java program to:

1.Create a base class Shape with methods draw() and calculateArea().

2.Create two subclasses:

    Circle: overrides draw() and calculateArea() to handle a circle.

    Cylinder: overrides draw() and overrides calculateArea() to calculate the total surface area of the cylinder 

3.Take input from the user to choose between circle and cylinder, and input relevant dimensions.


<img width="207" height="120" alt="image" src="https://github.com/user-attachments/assets/2177d99e-1f64-4b54-82e9-788f7dbf5fd5" />



## AIM:
To write a Java program to demonstrate runtime polymorphism using method overriding.

## ALGORITHM:
1. Create a base class Shape with draw() and calculateArea() methods.
2. Create a subclass Circle and override both methods.
3. Create a subclass Cylinder and override both methods.
4. Get the shape type from the user.
5. Read the required dimensions.
6. Call the overridden methods using the base class reference.
7. Display the result.

## PROGRAM:
```
Program to demonstrate polymorphism using method overriding in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class Shape {
    void draw() {
    }

    void calculateArea() {
    }
}

class Circle extends Shape {
    double radius;

    Circle(double radius) {
        this.radius = radius;
    }

    void draw() {
        System.out.println("Drawing a circle...");
    }

    void calculateArea() {
        double area = Math.PI * radius * radius;
        System.out.printf("Area: %.2f%n", area);
    }
}

class Cylinder extends Shape {
    double radius, height;

    Cylinder(double radius, double height) {
        this.radius = radius;
        this.height = height;
    }

    void draw() {
        System.out.println("Drawing a cylinder...");
    }

    void calculateArea() {
        double area = 2 * Math.PI * radius * (radius + height);
        System.out.printf("Area: %.2f%n", area);
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String type = sc.nextLine();

        Shape shape;

        if (type.equalsIgnoreCase("circle")) {
            double radius = sc.nextDouble();
            shape = new Circle(radius);
        } 
        else if (type.equalsIgnoreCase("cylinder")) {
            double radius = sc.nextDouble();
            double height = sc.nextDouble();
            shape = new Cylinder(radius, height);
        } 
        else {
            System.out.println("Invalid shape type.");
            return;
        }

        shape.draw();
        shape.calculateArea();
    }
}
```

## OUTPUT:
<img width="517" height="307" alt="image" src="https://github.com/user-attachments/assets/95546000-75e5-40fb-9f78-572b7fe07d6c" />

## RESULT:
Thus, the Java program to demonstrate polymorphism using method overriding was successfully executed and the output was verified.
