
# Ex.No:3(C) – ABSTRACTION

## QUESTION:
Description:
Create abstract class GameScore with method finalScore().
Subclasses:

ArcadeGame: score = baseScore + (level × 100)

PuzzleGame: score = (attempts ≤ 3) ? 1000 - (attempts × 100) : 500

Input Format:

First line: 1 or 2
Second line: base, level (or attempts)

Output Format:

Final score (int)


<img width="172" height="132" alt="image" src="https://github.com/user-attachments/assets/7df06153-4bec-4163-99e7-307b55ad719b" />


## AIM:
To write a Java program to demonstrate abstraction using abstract classes and method overriding.

## ALGORITHM:
1. Create an abstract class GameScore with abstract method finalScore().
2. Create subclass ArcadeGame.
3. Calculate score using baseScore + (level × 100).
4. Create subclass PuzzleGame.
5. Calculate score using the given attempts condition.
6. Get the game type and required input from the user.
7. Display the final score.

## PROGRAM:
```
Program to demonstrate abstraction using Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;

abstract class GameScore {
    abstract int finalScore();
}

class ArcadeGame extends GameScore {
    int baseScore, level;

    ArcadeGame(int baseScore, int level) {
        this.baseScore = baseScore;
        this.level = level;
    }

    int finalScore() {
        return baseScore + (level * 100);
    }
}

class PuzzleGame extends GameScore {
    int attempts;

    PuzzleGame(int attempts) {
        this.attempts = attempts;
    }

    int finalScore() {
        return attempts <= 3
                ? 1000 - (attempts * 100) : 500;
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int type = sc.nextInt();
        GameScore game;

        if (type == 1) {
            int base = sc.nextInt();
            int level = sc.nextInt();
            game = new ArcadeGame(base, level);
        } else {
            int attempts = sc.nextInt();
            game = new PuzzleGame(attempts);
        }

        System.out.println(game.finalScore());
    }
}
```

## OUTPUT:

<img width="542" height="246" alt="image" src="https://github.com/user-attachments/assets/248f9202-c4f5-451f-a93c-671ac7c7cdc7" />


## RESULT:
Thus, the Java program to demonstrate abstraction using abstract classes was successfully executed and the output was verified.
