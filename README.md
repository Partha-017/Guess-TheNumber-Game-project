# 🎮 Guess The Number Game (Java)

## 📌 Project Overview

The **Guess The Number Game** is a simple, interactive, console-based game developed using Java. In this game, the computer randomly generates a number between 1 and 100, and the player has to guess the correct number within a limited number of attempts.

The game consists of 3 rounds, with 5 attempts available in each round. Players receive points based on how quickly they guess the correct number. The final score is displayed after all rounds are completed.

## ✨ Features

- **Random Number Generation:** Generates a random number between 1 and 100.
- **3 Game Rounds:** Players can participate in 3 rounds.
- **Limited Attempts:** Each round provides a maximum of 5 attempts.
- **Smart Hints:** Displays "Too High" or "Too Low" hints after every incorrect guess.
- **Score System:** Awards higher points for guessing correctly with more attempts remaining.
- **Total Score:** Calculates and displays the final score after all rounds.
- **Interactive Gameplay:** Provides real-time feedback during the game.

## 🛠️ Technologies Used

- **Programming Language:** Java
- **Java Packages:**
  - `java.util.Random`
  - `java.util.Scanner`
- **Concepts:** Random Number Generation, Loops, Conditional Statements, User Input Handling.

## 📂 Project Structure

```text
Guess-The-Number-Game/
│
├── GuessTheNumberGame.java
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Java Development Kit (JDK 8 or above)
- VS Code, IntelliJ IDEA, Eclipse, or any Java-supported IDE.

### Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/Guess-The-Number-Game.git
```

**Step 2: Navigate to the project directory**

```bash
cd Guess-The-Number-Game
```

**Step 3: Compile the Java program**

```bash
javac GuessTheNumberGame.java
```

**Step 4: Run the game**

```bash
java GuessTheNumberGame
```

## 🎯 Game Rules

1. The computer randomly selects a number between 1 and 100.
2. The player gets 5 attempts to guess the correct number.
3. After each incorrect guess:
   - If the guess is too low, the game displays **"Too Low!"**
   - If the guess is too high, the game displays **"Too High!"**
4. If the player guesses correctly, points are awarded.
5. If all 5 attempts are used, the correct number is revealed.
6. The game continues for 3 rounds.
7. The final score is displayed at the end.

## 🏆 Scoring System

Points are awarded based on the number of attempts remaining when the player guesses correctly.

| Correct Guess | Points |
|---|---:|
| 1st Attempt | 5 |
| 2nd Attempt | 4 |
| 3rd Attempt | 3 |
| 4th Attempt | 2 |
| 5th Attempt | 1 |
| Unsuccessful Round | 0 |

**Maximum Possible Score: 15 Points**

## 🧠 Java Concepts Used

| Concept | Description |
|---|---|
| Random Class | Generates random numbers. |
| Scanner Class | Takes input from the player. |
| For Loop | Controls the 3 game rounds. |
| While Loop | Controls the guessing attempts. |
| If-Else Statements | Checks the player's guesses. |
| Boolean Variables | Tracks whether the number was guessed correctly. |
| Arithmetic Operators | Calculates the player's score. |

## 🔮 Future Improvements

- Add difficulty levels (Easy, Medium, Hard).
- Add a replay option.
- Implement a leaderboard.
- Add input validation for invalid entries.
- Display the correct answer and performance summary after each round.
- Develop a graphical user interface (GUI).

## 👨‍💻 Author

**Your Name**

## 📄 License

This project is developed for educational purposes and Java programming practice.

---

⭐ If you like this project, consider giving it a star on GitHub!
