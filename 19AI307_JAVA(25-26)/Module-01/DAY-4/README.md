# Ex.No:1(D) ARRAYS

## QUESTION:
Write a Java Program to Find the Average of Array Elements.



<img width="267" height="168" alt="image" src="https://github.com/user-attachments/assets/d74893ed-aa7a-4651-8d85-4fb087cdabc7" />

## AIM:

To write a Java program to find the average of elements in an array by accepting array elements from the user.

## ALGORITHM :
1. Start the program.
2. Import the Scanner class to get input from the user.
3. Create a Scanner object.
4. Read the size of the array.
5. Declare an integer array of the given size.
6. Initialize the sum to 0.
7. Read the array elements using a for loop.
8. Add all the elements and calculate their sum.
9. Calculate the average by dividing the sum by the array size.
10. Display the average using System.out.printf() with two decimal places.
11. Close the Scanner object.
12. Stop the program.



## PROGRAM:
 ```
Program to find the Average of Array Elements using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:

```
import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] arr = new int[n];
        int sum = 0;

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
            sum += arr[i];
        }

        double average = (double) sum / n;

        System.out.printf("The average of elements is %.2f", average);

        sc.close();
    }
}
```





## OUTPUT:

<img width="610" height="405" alt="image" src="https://github.com/user-attachments/assets/b186abd0-e835-440a-81c0-cc43a34e1997" />


## RESULT:
Thus, the Java program to find the average of array elements was successfully executed and the output was verified.

