# 🐦 AI Bird Game (Pygame + NEAT)

AI Bird Game is a learning project where I built a simple game using **Pygame** and trained an AI agent to play it using the **NEAT (NeuroEvolution of Augmenting Topologies)** algorithm.

The project is based on an online tutorial, but I implemented the code myself while learning how the system works step by step. The main goal was not to invent a new idea, but to deeply understand how **neuroevolution**, **game simulation**, and **AI decision-making** work in practice.

This project represents my first hands-on experience with AI applied to games.

---

## 🎯 Project Goals

- Learn how an AI agent can learn to play a game **without hard-coded rules**
- Understand the basics of **neuroevolution** and genetic algorithms
- Practice integrating **NEAT** with **Pygame**
- Improve Python skills through a real, visual project

---

## 🧠 How It Works

- The game environment is built using **Pygame**
- Each bird is controlled by a small neural network
- The neural networks are evolved using **NEAT**
- Birds receive inputs such as:
  - Distance to the next obstacle
  - Bird’s vertical position
- The output decides whether the bird should jump or not
- Over multiple generations, the population improves automatically

No pre-trained model is used — the AI learns only through evolution and fitness scores.

---

## 🛠 Technologies Used

- **Python**
- **Pygame**
- **NEAT-Python**
- Basic neural networks
- Genetic algorithms

---

## 📌 Project Status

🚧 **In progress**

The core gameplay and AI training logic are implemented.  
Possible future improvements include:
- Code refactoring and cleanup
- Better visualization of neural networks
- Adjustable training parameters
- Performance optimizations

---

## 📷 Screenshots & Demo

Screenshots and gameplay demos will be added later.

---

## 📚 What I Learned

- How NEAT evolves neural networks over generations
- How to connect AI decision-making to a game loop
- How fitness functions affect AI behavior
- How small changes in inputs impact learning results
- How to structure a Python project with external libraries

---

## ⚠ Disclaimer

This project is **educational** and based on a tutorial.  
The main value of this project is the learning process and understanding of AI concepts, not originality of the idea.

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/GlitchMage1/AI-Bird-Game.git
   pip install requirements.txt
   Run the game:
   python main.py

   
👤 Author
Created by Abdulloh
High school student learning AI, Python, and Computer Science
