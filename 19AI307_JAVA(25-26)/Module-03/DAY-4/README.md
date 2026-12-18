
# Ex.No:3(D) – INTERFACE

## QUESTION:
You are programming bots that analyze weather data. Each bot must implement a common interface and give a prediction.


 Bot Types:

SunBot: Predicts "HOT" if temperature > 30, else "MODERATE".

RainBot: Predicts "COLD" if temperature < 20, else "WARM".

Input:

temperature
botType (1 for SunBot, 2 for RainBot)Output:
Prediction as a string.


<img width="187" height="100" alt="image" src="https://github.com/user-attachments/assets/bb3182a4-3ab8-4913-a6a6-4da78bb75fd6" />


## AIM:
To write a Java program to demonstrate interfaces and implementation in Java.

## ALGORITHM:
1. Create an interface WeatherBot with a method predict().
2. Create a class SunBot that implements WeatherBot.
3. If temperature is greater than 30, display HOT; otherwise, display MODERATE.
4. Create a class RainBot that implements WeatherBot.
5. If temperature is less than 20, display COLD; otherwise, display WARM.
6. Get temperature and bot type from the user.
7. Display the prediction.

## PROGRAM:
```
Program to demonstrate interface in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

interface WeatherBot {
    String predict(int temperature);
}

class SunBot implements WeatherBot {
    public String predict(int temperature) {
        if (temperature > 30)
            return "HOT";
        else
            return "MODERATE";
    }
}

class RainBot implements WeatherBot {
    public String predict(int temperature) {
        if (temperature < 20)
            return "COLD";
        else
            return "WARM";
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int temperature = sc.nextInt();
        int type = sc.nextInt();

        WeatherBot bot;

        if (type == 1) {
            bot = new SunBot();
        } else {
            bot = new RainBot();
        }

        System.out.println(bot.predict(temperature));
    }
}
```

## OUTPUT:
<img width="516" height="210" alt="image" src="https://github.com/user-attachments/assets/c39f9a31-55a1-4d05-8b71-bc90db6b5748" />


## RESULT:
Thus, the Java program to demonstrate interfaces using weather prediction was successfully executed and the output was verified.
