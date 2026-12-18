
# Ex.No:5(A) – INPUTSTREAMREADER

## QUESTION:
Write a Java program to read user input from the keyboard using InputStreamReader.


<img width="290" height="85" alt="image" src="https://github.com/user-attachments/assets/86a51d30-7c75-4911-8f7d-29f6c3e91a76" />



## AIM:
To write a Java program to read input from the keyboard using the InputStreamReader class.

## ALGORITHM:
1. Import the InputStreamReader and BufferedReader classes.
2. Create an InputStreamReader object to read keyboard input.
3. Pass the InputStreamReader object to BufferedReader.
4. Read the user's name using readLine().
5. Display a welcome message using the entered name.

## PROGRAM:
```
Program to demonstrate InputStreamReader in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```
import java.io.*;

class prog {
    public static void main(String[] args) throws IOException {
        InputStreamReader isr =
            new InputStreamReader(System.in);

        BufferedReader br = new BufferedReader(isr);

        String name = br.readLine();

        System.out.println("Hello, " + name + "!");
    }
}
```

## OUTPUT:

<img width="377" height="235" alt="image" src="https://github.com/user-attachments/assets/d65d7954-4bda-401a-aaf3-00aedfa71042" />


## RESULT:
Thus, the Java program to read user input from the keyboard using InputStreamReader was successfully executed and the output was verified.
