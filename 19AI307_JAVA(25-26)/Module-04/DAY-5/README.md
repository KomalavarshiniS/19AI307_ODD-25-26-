
# Ex.No:4(E) – DESIGN PATTERN – BEHAVIOURAL PATTERN

## QUESTION:
Create an Article class where changes to the content are saved as mementos. Let the user view and restore any saved version.

<img width="323" height="158" alt="image" src="https://github.com/user-attachments/assets/165fa487-39b0-4d9e-9f52-3ddff4f5c8a4" />


## AIM:
To write a Java program to implement the Memento Design Pattern and save and restore previous versions of an article.

## ALGORITHM:
1. Create a Memento class to store article content.
2. Create an Article class to manage the article content.
3. Create an ArrayList to store all saved versions.
4. Define a method to save each version.
5. Define a method to restore a particular version.
6. Get the number of versions and article contents from the user.
7. Get the version number to restore.
8. Check whether the version number is valid.
9. Display the restored content or "Invalid version".

## PROGRAM:
```
Program to demonstrate Memento Design Pattern in Java
Developed by: KOMALAVARSHINI S
RegisterNumber: 212224230133
```

## SOURCE CODE:
```java
import java.util.Scanner;
import java.util.ArrayList;

class Memento {
    private String content;

    Memento(String content) {
        this.content = content;
    }

    String getContent() {
        return content;
    }
}

class Article {
    private ArrayList<Memento> versions = new ArrayList<>();

    void saveVersion(String content) {
        versions.add(new Memento(content));
    }

    String restoreVersion(int version) {
        if (version < 1 || version > versions.size()) {
            return "Invalid version";
        }

        return versions.get(version - 1).getContent();
    }
}

class prog {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        Article article = new Article();

        int n = sc.nextInt();
        sc.nextLine();

        for (int i = 0; i < n; i++) {
            String content = sc.nextLine();
            article.saveVersion(content);
        }

        int version = sc.nextInt();

        System.out.println(article.restoreVersion(version));
    }
}
```

## OUTPUT:

<img width="740" height="448" alt="image" src="https://github.com/user-attachments/assets/60334b5c-9420-4c14-b1a2-7fa6fdbb78c5" />


## RESULT:
Thus, the Java program to implement the Memento Behavioural Design Pattern for saving and restoring article versions was successfully executed and the output was verified.

