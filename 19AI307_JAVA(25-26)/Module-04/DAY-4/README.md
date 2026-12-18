
# Ex.No:4(D) – DESIGN PATTERN – ABSTRACT FACTORY

## QUESTION:
You’re creating a cross-platform UI tool using the Abstract Factory pattern. Implement factories to create Button and Checkbox for "dark" and "light" themes. Let the user choose the theme, then generate UI components and display their types.


<img width="227" height="123" alt="image" src="https://github.com/user-attachments/assets/0ac14ac8-39ec-4ac7-9ac6-c7c0f4b311ae" />


## AIM:
To write a Java program to implement the Abstract Factory Design Pattern for creating UI components based on different themes.

## ALGORITHM:
1. Create an interface Button with a method display().
2. Create an interface Checkbox with a method display().
3. Implement DarkButton and DarkCheckbox classes.
4. Implement LightButton and LightCheckbox classes.
5. Create an abstract factory interface UIFactory.
6. Create DarkFactory and LightFactory classes.
7. Get the theme from the user.
8. Create the appropriate factory based on the theme.
9. Display the created Button and Checkbox.
10. If the theme is invalid, display "Invalid theme".

## PROGRAM:
```
Program to demonstrate Abstract Factory Design Pattern in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

interface Button {
    void display();
}

interface Checkbox {
    void display();
}

class DarkButton implements Button {
    public void display() {
        System.out.println("Dark Button created");
    }
}

class DarkCheckbox implements Checkbox {
    public void display() {
        System.out.println("Dark Checkbox created");
    }
}

class LightButton implements Button {
    public void display() {
        System.out.println("Light Button created");
    }
}

class LightCheckbox implements Checkbox {
    public void display() {
        System.out.println("Light Checkbox created");
    }
}

interface UIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class DarkFactory implements UIFactory {
    public Button createButton() {
        return new DarkButton();
    }

    public Checkbox createCheckbox() {
        return new DarkCheckbox();
    }
}

class LightFactory implements UIFactory {
    public Button createButton() {
        return new LightButton();
    }

    public Checkbox createCheckbox() {
        return new LightCheckbox();
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String theme = sc.nextLine();

        UIFactory factory;

        if (theme.equalsIgnoreCase("dark")) {
            factory = new DarkFactory();
        } 
        else if (theme.equalsIgnoreCase("light")) {
            factory = new LightFactory();
        } 
        else {
            System.out.println("Invalid theme");
            return;
        }

        Button button = factory.createButton();
        Checkbox checkbox = factory.createCheckbox();

        button.display();
        checkbox.display();
    }
}
```

## OUTPUT:

<img width="517" height="285" alt="image" src="https://github.com/user-attachments/assets/dbafbbc3-2303-4c1d-8eb8-9b3278f90fa6" />


## RESULT:
Thus, the Java program to implement the Abstract Factory Design Pattern for creating Dark and Light UI components was successfully executed and the output was verified.
