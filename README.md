# TicTacToe (Kursova)

A console-based Tic-Tac-Toe game implemented in C# as a coursework project (`Kursova`)

## Project Structure
The repository is organized into a Visual Studio solution (`Kursova.sln`) containing the main project directory (`Kursova/`):

* **`Program.cs`** — Application entry point, console rendering, and main game loop.
* **`GameEngine.cs`** — Core game logic, turn handling, move validation, and win/draw condition checks.
* **`GameState.cs`** — Enum/state definitions representing the current status of a match (e.g., in progress, win, draw).
* **`Cell.cs`** — Data model representing individual board cells and their states (empty, X, O).
* **`Menu.cs`** — Console menu navigation and game mode/option selection.
* **`Kursova.csproj`** — C# project configuration file.

## Getting Started

### Prerequisites
* [.NET SDK](https://dotnet.microsoft.com/download) (compatible with the target framework specified in `Kursova/Kursova.csproj`)
* Visual Studio, JetBrains Rider, or VS Code (optional)

### Installation & Running

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/MegaTron443/TicTacToe.git](https://github.com/MegaTron443/TicTacToe.git)
   cd TicTacToe
   ```
Build and run using the .NET CLI:
dotnet run --project Kursova/Kursova.csproj
(Alternatively, open Kursova.sln in Visual Studio and press F5 to build and run.)
### License
- This project was created for educational/coursework purposes. Feel free to explore and modify the code.
