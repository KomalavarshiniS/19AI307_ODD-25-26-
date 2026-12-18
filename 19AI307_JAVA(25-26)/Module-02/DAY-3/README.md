
# Ex.No:2(C) – ACCESS SPECIFIERS

## QUESTION:
Write a Java program to create a class called Person with private instance variables name, age. and country. Provide public getter and setter methods to access and modify these variables.

```
public class Person {
  
    private String name;
    private int age;
    private String country;

   
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }

    
    public int getAge() {
        return age;
    }
    public void setAge(int age) {
        this.age = age;
    }

    
    public String getCountry() {
        return country;
    }
    public void setCountry(String country) {
        this.country = country;
    }
}

Continue your code

```

## AIM:
To write a Java program to demonstrate access specifiers using private variables and public getter and setter methods.

## ALGORITHM:
1. Start the program.
2. Create a class named Person.
3. Declare name, age, and country as private variables.
4. Create public getter methods to return the variable values.
5. Create public setter methods to assign values to the variables.
6. Create an object of the Person class in the main() method.
7. Read name, age, and country from the user.
8. Set the values using setter methods.
9. Display the values using getter methods.
10. Stop the program.

## PROGRAM:
```
Program to demonstrate Access Specifiers using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

class Person {
    private String name;
    private int age;
    private String country;

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getAge() {
        return age;
    }

    public void setAge(int age) {
        this.age = age;
    }

    public String getCountry() {
        return country;
    }

    public void setCountry(String country) {
        this.country = country;
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Person p = new Person();

        p.setName(sc.nextLine());
        p.setAge(sc.nextInt());
        sc.nextLine();
        p.setCountry(sc.nextLine());

        System.out.println("Person 1");
        System.out.println("Name: " + p.getName());
        System.out.println("Age: " + p.getAge());
        System.out.println("Country: " + p.getCountry());

        sc.close();
    }
}
```

## OUTPUT:
<img width="515" height="372" alt="image" src="https://github.com/user-attachments/assets/64acd6af-f350-47fe-85ed-3bf4b3aa55aa" />



## RESULT:
Thus, the Java program to demonstrate access specifiers using private variables and public getter and setter methods was successfully executed and the output was verified.
