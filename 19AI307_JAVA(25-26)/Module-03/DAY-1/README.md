
# Ex.No:3(A) – INHERITANCE AND AGGREGATION

## QUESTION:
A food delivery application manages food orders made by two categories of users: NormalUser and PrimeUser.

Create a base class Order with attributes orderId, customerName, totalAmount, and deliveryCharge.

Create two derived classes:
1. NormalUser – finalAmount = totalAmount + deliveryCharge.
2. PrimeUser – finalAmount = totalAmount + (deliveryCharge × 0.5).

Accept exactly three orders and display their details and final payable amount.


```
import java.util.Scanner;
import java.text.DecimalFormat;

class Order {
    String orderId;
    String customerName;
    double totalAmount;
    double deliveryCharge;

    public Order(String orderId, String customerName, double totalAmount, double deliveryCharge) {
        this.orderId = orderId;
        this.customerName = customerName;
        this.totalAmount = totalAmount;
        this.deliveryCharge = deliveryCharge;
    }

    double calculateFinalAmount() {
        return totalAmount + deliveryCharge;
    }

    void display(String userType) {
        DecimalFormat df = new DecimalFormat("0.00");
        System.out.println("Order ID: " + orderId);
        System.out.println("Customer Name: " + customerName);
        System.out.println("User Type: " + userType);
        System.out.println("Total Amount: " + totalAmount);
        System.out.println("Delivery Charge: " + deliveryCharge);
        System.out.println("Final Amount: " + df.format(calculateFinalAmount()));
        
    }
}

 

//Continue your code here

```


## AIM:
To write a Java program to demonstrate inheritance by creating a base class Order and derived classes NormalUser and PrimeUser.

## ALGORITHM:
1. Start the program.
2. Create a base class named Order.
3. Declare orderId, customerName, totalAmount, and deliveryCharge.
4. Create a method to calculate the final amount.
5. Create a derived class NormalUser that inherits Order.
6. Create a derived class PrimeUser that inherits Order.
7. For NormalUser, add the full delivery charge.
8. For PrimeUser, apply a 50% discount on the delivery charge.
9. Read exactly three order details from the user.
10. Display the order details and final amount.
11. Stop the program.

## PROGRAM:
```
Program to demonstrate Inheritance using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;
import java.text.DecimalFormat;

class Order {
    String orderId;
    String customerName;
    double totalAmount;
    double deliveryCharge;

    Order(String orderId, String customerName,
          double totalAmount, double deliveryCharge) {
        this.orderId = orderId;
        this.customerName = customerName;
        this.totalAmount = totalAmount;
        this.deliveryCharge = deliveryCharge;
    }

    double calculateFinalAmount() {
        return totalAmount + deliveryCharge;
    }

    void display(String userType) {
        DecimalFormat df = new DecimalFormat("0.00");

        System.out.println("Order ID: " + orderId);
        System.out.println("Customer Name: " + customerName);
        System.out.println("User Type: " + userType);
        System.out.println("Total Amount: " + totalAmount);
        System.out.println("Delivery Charge: " + deliveryCharge);
        System.out.println("Final Amount: " +
                           df.format(calculateFinalAmount()));
    }
}

class NormalUser extends Order {
    NormalUser(String id, String name, double amount, double charge) {
        super(id, name, amount, charge);
    }
}

class PrimeUser extends Order {
    PrimeUser(String id, String name, double amount, double charge) {
        super(id, name, amount, charge);
    }

    double calculateFinalAmount() {
        return totalAmount + (deliveryCharge * 0.5);
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        for (int i = 0; i < 3; i++) {
            String type = sc.nextLine();
            String id = sc.nextLine();
            String name = sc.nextLine();
            double amount = sc.nextDouble();
            double charge = sc.nextDouble();
            sc.nextLine();

            Order obj;

            if (type.equalsIgnoreCase("Prime")) {
                obj = new PrimeUser(id, name, amount, charge);
            } else {
                obj = new NormalUser(id, name, amount, charge);
            }

            obj.display(type);
        }

        sc.close();
    }
}
```

## OUTPUT:
<img width="517" height="515" alt="image" src="https://github.com/user-attachments/assets/0323f15e-2c94-4d31-af9f-fc87dcbcd17e" />



## RESULT:
Thus, the Java program to demonstrate inheritance using the Order, NormalUser, and PrimeUser classes was successfully executed and the output was verified.
