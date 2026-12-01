
# 🎮 Conway's Game of Life

An interactive Python implementation of Conway's Game of Life, a cellular automaton created by mathematician John Conway.

## 🌟 Features

- Dynamic grid simulation
- Interactive controls
- Pattern presets
- Real-time population statistics
- Generation tracking
- Toroidal boundaries (if enabled in the implementation)

## 🧠 How It Works

Each cell can be either Alive or Dead.

The simulation follows four rules:

1. Underpopulation: A living cell with fewer than two living neighbours dies.
2. Survival: A living cell with two or three living neighbours survives.
3. Overpopulation: A living cell with more than three living neighbours dies.
4. Reproduction: A dead cell with exactly three living neighbours becomes alive.

## ⚙️ Algorithm

1. Initialize the grid.
2. Count the live neighbours of each cell.
3. Apply the four rules.
4. Generate the next state.
5. Repeat the process.

## ⏱️ Complexity

For a grid with R rows and C columns:

Time Complexity: O(R × C) per generation.

Space Complexity: O(R × C) when using a separate next-generation grid.

## 🛠️ Technologies

- Python
- Object-Oriented Programming
- Algorithms
- Terminal Interface

## 📸 Demo

Screenshots and GIF demonstrations will be added here.

## 👩‍💻 Author

Hritrisha

[GitHub Profile](https://github.com/algozeb)
