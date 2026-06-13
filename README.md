# 🐍 Snake Game: Classic Game with a Twist

A console-based Snake game built with **MASM (x86 Assembly)** and **Irvine32** library. The twist? Randomly generated enemy snakes appear on the board as additional obstacles.

## 🎮 Gameplay

- Control your snake using keyboard inputs
- Eat food to grow longer and increase score
- Avoid collisions with:
  - Walls
  - Yourself
  - Randomly moving enemy snakes

## 🛠️ Tech Stack

- **Language:** Assembly (MASM)
- **Library:** Irvine32
- **IDE:** Visual Studio

## 🚀 Features

- Real-time player controls
- Random snake generation & movement
- Score display
- Game-over detection

## 📦 Deliverables

- Fully functional console executable
- Well-commented MASM source code
- User guide

## 👥 Authors

- Malik Abdul Wahab 

## 📁 Project Structure

├── main.asm # Entry point & game loop
├── draw.asm # Drawing functions (snake, food, walls)
├── collision.asm # Collision detection logic
├── movement.asm # Player & enemy snake movement
├── score.asm # Score tracking & display
└── README.md


## 🏃 How to Run

1. Open project in **Visual Studio** with MASM support
2. Ensure **Irvine32** library is linked
3. Build and run (Ctrl+F5)

## 🎯 Game Controls

| Key | Action |
|-----|--------|
| W / ↑ | Move Up |
| S / ↓ | Move Down |
| A / ← | Move Left |
| D / → | Move Right |
| X | Exit Game |


