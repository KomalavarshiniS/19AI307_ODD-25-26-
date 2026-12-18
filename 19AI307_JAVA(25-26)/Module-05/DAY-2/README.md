
# Ex.No:5(B) – SERIALIZATION AND DESERIALIZATION

## QUESTION:
Write a Java program to serialize a collection of objects (like ArrayList<Student>) into a file.


<img width="485" height="186" alt="image" src="https://github.com/user-attachments/assets/6c2d47e3-725b-4157-891c-63a97c62b779" />


## AIM:
To write a Java program to demonstrate serialization and deserialization of an ArrayList of Student objects using ObjectOutputStream and ObjectInputStream.

## ALGORITHM:
1. Import java.io and java.util packages.
2. Create a Student class that implements Serializable.
3. Declare student ID, name, and marks.
4. Create an ArrayList to store Student objects.
5. Read the number of students from the user.
6. Read student details and add them to the ArrayList.
7. Use ObjectOutputStream to serialize the ArrayList into students.dat.
8. Use ObjectInputStream to deserialize the objects from the file.
9. Display the deserialized student details.

## PROGRAM:
```
Program to demonstrate Serialization and Deserialization in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.io.*;
import java.util.*;

class Student implements Serializable {
    int id;
    String name;
    double marks;

    Student(int id, String name, double marks) {
        this.id = id;
        this.name = name;
        this.marks = marks;
    }

    public String toString() {
        return "Student{id=" + id + ", name='" + name +
               "', marks=" + marks + "}";
    }
}

class prog {
    public static void main(String[] args) throws Exception {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        ArrayList<Student> students = new ArrayList<>();

        for (int i = 0; i < n; i++) {
            int id = sc.nextInt();
            sc.nextLine();

            String name = sc.nextLine();
            double marks = sc.nextDouble();

            students.add(new Student(id, name, marks));
        }

        ObjectOutputStream out =
            new ObjectOutputStream(
                new FileOutputStream("students.dat"));

        out.writeObject(students);
        out.close();

        System.out.println(
            "Students serialized successfully into: students.dat");

        ObjectInputStream in =
            new ObjectInputStream(
                new FileInputStream("students.dat"));

        ArrayList<Student> result =
            (ArrayList<Student>) in.readObject();

        in.close();

        System.out.println(
            "Students deserialized successfully from: students.dat");

        System.out.println();
        System.out.println("Deserialized Students:");

        for (Student s : result) {
            System.out.println(s);
        }
    }
}
```

## OUTPUT:

<img width="945" height="647" alt="image" src="https://github.com/user-attachments/assets/73a58d94-f9c4-4528-a14f-212afd19a5fc" />


## RESULT:
Thus, the Java program to serialize and deserialize a collection of Student objects using ObjectOutputStream and ObjectInputStream was successfully executed and the output was verified.

