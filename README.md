# 🔐 Secret Language Encoder (Python Project)

A simple Python-based **secret text encoding system** that converts normal text into a coded format using word manipulation and random character generation. This project demonstrates basic concepts of string handling, loops, conditions, and randomness in Python.

---

## 🚀 Features

- ✏️ Converts normal text into secret encoded text
- 🔄 Word-by-word processing
- 🔁 Handles different word lengths:
  - Single-letter words
  - Two-letter words (swap logic)
  - Words greater than two letters (rotation logic)
- 🎲 Adds random 3-letter strings at the beginning and end of words
- 📦 Stores output in a list format

---

## 🧠 How It Works

For each word in the input:

1. The text is split into individual words
2. Each word is processed based on its length:
   - **Length = 1:** kept as is (or minimal change)
   - **Length = 2:** letters are swapped
   - **Length > 2:** first letter is moved to the end
3. Random 3-letter strings are generated using Python’s `random.choice()`
4. Final format:
5. 5. All encoded words are stored in a list and displayed

---

## 🛠️ Technologies Used

- Python 3
- Random module
- String manipulation
- Loops and conditional statements

---

## 📂 Project Structure
---

## ▶️ How to Run

1. Clone the repository:
2. 2. Navigate to project folder:
. 3. Run the program:
---

## 💡 Example

### Input:
(Note: Random values will change every time you run the program)

---

## 📌 Future Improvements

- 🔓 Add decoder (reverse encryption)
- 💬 Build GUI version using Tkinter
- 🌐 Convert into web-based app using Flask
- 🔐 Add password/key-based encryption
- 💾 Save encrypted messages to file

---

## 👨‍💻 Author

Created as a beginner-friendly Python project to understand:
- String manipulation
- Basic encryption logic
- Random module usage
- Problem solving skills

---

## ⭐ Support

If you like this project, give it a ⭐ on GitHub and feel free to improve it!
