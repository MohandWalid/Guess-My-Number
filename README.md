# 🎮 Guess My Number

An interactive **number-guessing game** built using **HTML, CSS, and vanilla JavaScript**.  
The player has to guess a randomly generated number between **1 and 20**. The game provides instant feedback, keeps track of the score and highscore, and allows restarting the game at any time.

---

## 📸 Project Screenshots

**Game Start:**  
![Game Start](screenshots/Screenshot%202025-11-26%20144931.png)

**After a Wrong Guess:**  
![Wrong Guess](screenshots/Screenshot%202025-11-26%20144941.png)

**After a Correct Guess:**  
![Correct Guess](screenshots/Screenshot%202025-11-26%20144954.png)

> _Note:_ Replace the paths with your actual screenshot files in a `screenshots` folder.

---

## ✨ Features

- Random secret number generated on each game start
- Score system starting at 20, decreasing with each wrong guess
- Instant feedback for:
  - `📈 Too high!`
  - `📉 Too low!`
  - `🎉 Correct Number!`
  - `🤡 You lose!`
- Highscore system that updates automatically
- Visual effects on winning (background color changes, number box expands)
- “Again” button to restart the game without refreshing the page

---

## 🧰 Technologies Used

- **HTML5** – Structure and layout
- **CSS3** – Styling and responsive design
- **JavaScript** – DOM manipulation, event handling, game logic

---

## 📝 What I Learned

- Generating **random numbers** in JavaScript
- Handling **user input and events** dynamically
- Updating UI elements in real-time (text, colors, styles)
- Implementing a **score and highscore system**
- Resetting game state and managing game logic efficiently

---

## 🚀 How to Play

1. Open `index.html` in a browser
2. Enter a number between 1 and 20
3. Click **Check** to submit your guess
4. Follow the feedback messages:
   - Too high → guess lower
   - Too low → guess higher
   - Correct → you win!
5. Click **Again** to restart the game

---

## 📁 Folder Structure

│
├─ index.html
├─ style.css
├─ script.js
├─ README.md
└─ screenshots/
├─ start.png
├─ wrong.png
└─ correct.png
