

# Ex.No:5(C) – FILE HANDLING USING JAVA

## QUESTION:
Write a Java program to count the number of characters in a file.

<img width="402" height="108" alt="image" src="https://github.com/user-attachments/assets/231f147a-a4e0-4a43-8c2d-c30dbcfa37e6" />



## AIM:
To write a Java program to create a file, write text into it, and count the total number of characters using file handling.

## ALGORITHM:
1. Import the Scanner and Java I/O packages.
2. Get a text input from the user.
3. Create a file using FileWriter.
4. Write the input text into the file.
5. Close the FileWriter.
6. Open the file using FileReader.
7. Read each character from the file.
8. Count the total number of characters.
9. Display the character count.
10. Close the FileReader.

## PROGRAM:
 ```
Program to count the number of characters in a file using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java id="c7m4px"
import java.util.Scanner;
import java.io.*;

class prog {
    public static void main(String[] args) throws IOException {
        Scanner sc = new Scanner(System.in);

        String text = sc.nextLine();

        FileWriter fw = new FileWriter("sample.txt");
        fw.write(text);
        fw.close();

        FileReader fr = new FileReader("sample.txt");

        int count = 0;
        int ch;

        while ((ch = fr.read()) != -1) {
            count++;
        }

        fr.close();

        System.out.println(
            "Number of characters written to the file: " + count);
    }
}
```

## OUTPUT:

<img width="820" height="280" alt="image" src="https://github.com/user-attachments/assets/6db3c0c5-d92d-4cee-9f2f-2df4ed2018f9" />



## RESULT:
Thus, the Java program to write text into a file and count the number of characters using FileWriter and FileReader was successfully executed and the output was verified.
