# 🎯 Number Guessing Game

A simple command-line number guessing game written in C. The program generates a random number between 1 and 100, and challenges you to guess it with hints after each attempt.

---

## 📁 File Structure

```
number-guessing-game/
├── main.c        # Source code
├── main.exe      # Compiled executable (Windows)
└── README.md     # Project documentation
```

---

## 🎮 How It Works

| Step | Description |
|------|-------------|
| 1 | Program generates a random number between **1 and 100** |
| 2 | Player enters a guess |
| 3 | Program responds with **TOO LOW**, **TOO HIGH**, or **CORRECT** |
| 4 | Game ends when the correct number is guessed |
| 5 | Total number of tries is displayed |

---

## 🔧 Compile & Run

**Compile:**
```bash
gcc main.c -o main
```

**Run (Windows):**
```bash
main.exe
```

**Run (Linux/Mac):**
```bash
./main
```

---

## 💻 Sample Output

```
*** NUMBER GUESSING GAME ***
Guess a number between 1 - 100: 50
TOO LOW!
Guess a number between 1 - 100: 75
TOO HIGH!
Guess a number between 1 - 100: 63
CORRECT!
The answer is 63
It took you 3 tries
```

---

## ⚙️ Concepts Used

- `srand(time(NULL))` — Seeds random number generator with current time
- `rand() % (max - min + 1) + min` — Generates number in range [1, 100]
- `do...while` loop — Ensures at least one guess is taken
- `scanf` — Reads player input from stdin

---

## 👩‍💻 Author

**Makkena Vennela**  
B.Tech — Artificial Intelligence & Data Science  
PACE Institute of Technology & Sciences
