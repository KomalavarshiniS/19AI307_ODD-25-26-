# Ex.No:2(A) CLASS AND OBJECT

## QUESTION:
Create a class City with attributes: cityName (String), population (long), area (double). Create an object. Print all details.
```
import java.util.Scanner;
class City {

    String cityName;
    long population;
    double area;

    void printDetails() {
           // Your Code Here
    }
}

class prog {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
         // Your Code Here
         scanner.close();
    }
}

```


<img width="287" height="192" alt="image" src="https://github.com/user-attachments/assets/5d4f9680-13ed-4c01-9e8f-294d048c6348" />



## AIM:
To write a Java program to create a class and object, assign values to attributes, and display the city details.
## ALGORITHM :
1. Start the program.
2. Create a class named City.
3. Declare three attributes: cityName, population, and area.
4. Create a method printDetails() to display the city details.
5. Create an object of the City class.
6. Read the city name, population, and area from the user.
7. Assign the values to the object attributes.
8. Call the printDetails() method.
9. Stop the program.
## PROGRAM:
```
Program to implement Class and Object using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```
## SOURCE CODE:
```
import java.util.Scanner;

class City {
    String cityName;
    long population;
    double area;

    void printDetails() {
        System.out.println("City Name: " + cityName);
        System.out.println("Population: " + population);
        System.out.println("Area: " + area);
    }
}

class prog {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        City c = new City();

        c.cityName = scanner.nextLine();
        c.population = scanner.nextLong();
        c.area = scanner.nextDouble();

        c.printDetails();

        scanner.close();
    }
}
```
## OUTPUT:
<img width="512" height="337" alt="image" src="https://github.com/user-attachments/assets/98a59611-b579-480f-81c6-75ab997d4eef" />



## RESULT:
Thus, the Java program to create a class and object named City and display its details was successfully executed and the output was verified.




