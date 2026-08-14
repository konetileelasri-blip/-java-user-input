# Java User Input

A simple Java program that demonstrates how to accept input from the user using the `Scanner` class.

## 📌 Topics Covered

* `Scanner` class
* Reading String input
* Reading Integer input
* User interaction
* Displaying user input

## 📂 Project Structure

```text
java-user-input/
│
├── UserInput.java
└── README.md
```

## 💻 Program

The `UserInput.java` program asks the user to enter their name and age. It then displays the entered information.

## 🔹 Scanner Class

The `Scanner` class is used to read input from the keyboard.

```java
Scanner scanner = new Scanner(System.in);
```

### Reading a String

```java
String name = scanner.nextLine();
```

### Reading an Integer

```java
int age = scanner.nextInt();
```

## ▶️ How to Run

### Compile

```bash
javac UserInput.java
```

### Run

```bash
java UserInput
```

## 🖥️ Sample Output

```text
Enter your name: John
Enter your age: 25

--- User Details ---
Name: John
Age: 25
```

## 🎯 Purpose

This project is designed for Java beginners to understand how to take input from users and use that input in a Java program.

## 👨‍💻 Author
K.Leelasri

## 📄 License

This project is for educational purposes.
# -java-user-input
