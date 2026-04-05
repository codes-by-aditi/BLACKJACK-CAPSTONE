# 🃏 Blackjack Capstone Project (Python)

A command-line Blackjack game built using Python. This project simulates the classic casino card game where the player competes against the computer (dealer) using standard Blackjack rules.

---

## 🚀 Features

* 🎴 Random card dealing using Python's `random` module
* 🧠 Smart score calculation with Ace handling (1 or 11)
* 🃏 Blackjack detection (Ace + 10 = instant win)
* 🤖 Dealer logic (draws cards until score ≥ 17)
* 🔁 Replay option to play multiple rounds
* 🎨 Clean UI with ASCII art (via `art.py`)

---

## 🧩 Game Rules

* The goal is to get as close to **21** as possible without going over.
* Number cards count as their value.
* Face cards (J, Q, K) count as **10**.
* Ace can be **11 or 1** depending on the score.
* If you hit exactly **21 with 2 cards → Blackjack 🎉**
* Dealer must draw cards until their score is **at least 17**.

---

## 🛠️ Tech Stack

* Python 🐍
* CLI (Command Line Interface)
* Random module

---

## 📂 Project Structure

BLACKJACK-CAPSTONE/
│── Blackjack_Capstone.py   # Main game logic
│── art.py                  # ASCII logo
│── README.md               # Project documentation
│── .gitignore              # Ignored files

---

## ▶️ How to Run

1. Clone the repository:

```
git clone https://github.com/codes-by-aditi/BLACKJACK-CAPSTONE.git
```

2. Navigate to the folder:

```
cd BLACKJACK-CAPSTONE
```

3. Run the game:

```
python Blackjack_Capstone.py
```

---

## 🎮 Sample Gameplay

```
Your cards: [10, 7], current score: 17
Computer's first card: 9

Type 'y' to get another card, type 'n' to pass:
```

---

## 💡 Concepts Used

* Functions and modular programming
* Conditional statements
* Loops (while loop)
* Lists and list operations
* Basic game logic design

---

## 📌 Future Improvements

* Add GUI (Tkinter or PyGame)
* Add betting system 💰
* Multiplayer support
* Sound effects 🔊

---

## 👩‍💻 Author

**Aditi Chaudhary**
🔗 https://github.com/codes-by-aditi

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub!
