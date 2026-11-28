# DigDown

> 🚧 **Work in progress.** The core gameplay works, but DigDown is still being built. Weather, events, special tiles and more are planned. See the [Roadmap](#roadmap).

A text-based Java console game where you **dig down** through a scrolling grid. Each turn, choose to move **left, middle or right** while the ground scrolls up beneath you and new rows appear at the bottom. Dodge the bombs to keep digging.

---

## How It Works

```
🖼️🖼️⬇️🖼️🖼️      ⬇️ = You (always on the top row)
🖼️💣🖼️🖼️🖼️      💣 = Bomb
🖼️🖼️🖼️🖼️💣      🖼️ = Safe ground
🖼️🖼️🖼️🖼️🖼️
...
```

- The board is a **10 × 5 grid**. You start at the top, in the middle column.
- **5 bombs** are placed randomly on the board.
- Each turn, pick **Left, Middle or Right**. The whole board shifts up one row (you dig down), and a **new random row** is generated at the bottom.
- Moving onto a **bomb** ends the game, and you can choose to play again.
- At the left or right wall, only the moves that stay on the board are offered.

---

## Current Features

- Randomly generated 2D grid with bomb placement
- Scrolling "dig down" movement with a new row generated every turn
- Left / Middle / Right movement with wall detection
- Game over screen with a **Play Again** option
- Input validation so invalid choices don't crash the game

---

## Roadmap

The full design is still evolving. Here's what's planned:

- [ ] **Tile system:** replace the number grid with `Tile` objects (an abstract `Tiles` class has been started)
- [ ] **Health, score and gold**
- [ ] **Consumable tiles:** restore health, increase max health, shields, faster scrolling, refresh the board, gold
- [ ] **Danger tiles:** different hazards that deal different amounts of damage
- [ ] **New areas (biomes)** that change as you dig deeper
- [ ] **Shop** to spend gold
- [ ] **Weather and random events**
- [ ] **Special tiles**
- [ ] **A goal / win condition** for reaching a certain depth

### Sketch plan
An early (not final) design of the tile system:

![DigDown sketch plan](Dig%20Down%20Sketch%20Plan.drawio.png)

---

## Java Concepts Used

| Concept | Where it's used |
|---------|-----------------|
| **2D arrays** | The game board (`int[row][column]`) |
| **Array shifting** | Moving every row up one to create the "dig down" effect |
| **Random** | Bomb placement and new row generation |
| **OOP** | `GameObject` class with private fields, getters and constructors |
| **Exception handling** | `try/catch` to handle invalid input |
| **Loops, conditionals, Scanner** | Game loop, wall detection and player input |
| **Text blocks** | The "GAME OVER" and "THANKS FOR PLAYING" banners |

---

## Project Structure

```
DigDown/
├── Main.java             # Entry point: creates the game and starts it
├── GameObject.java       # Game logic: board, bombs, movement, game over
├── Tiles/
│   └── Tiles.java        # (Planned) abstract base class for the tile system
└── docs/
    └── sketch-plan.png   # Early design sketch
```

---

## How to Run

### Step 1: Install Java
You need the **Java Development Kit (JDK) 17 or newer**.

1. If you don't have it, download a free JDK from [Adoptium](https://adoptium.net/) and install it. Use the default options; on Windows, make sure **"Set JAVA_HOME"** and **"Add to PATH"** are checked.
2. Check that it worked by opening a terminal and running:
   ```bash
   java -version
   javac -version
   ```
   Both should print a version number (17 or higher). If you see "not recognized" or "command not found," see [Troubleshooting](#troubleshooting).

### Step 2: Download the project
Choose one:

- **With Git:**
  ```bash
  git clone https://github.com/KirisutoK/DigDown.git
  cd DigDown
  ```
- **Without Git:** on this page, click the green **Code** button → **Download ZIP**, then unzip it.

### Step 3: Run it

#### Option A: IntelliJ IDEA
1. Open IntelliJ → **File → Open** → select the **DigDown** folder → **OK**.
2. If IntelliJ asks for a JDK (a yellow bar at the top), click **Setup SDK** and choose the JDK you installed.
3. In the Project panel on the left, right-click **Main.java** → **Run 'Main.main()'**.
4. The game starts in the **Run** window at the bottom. Click inside it to type your moves.

#### Option B: VS Code
1. Install the **Extension Pack for Java** from the Extensions tab.
2. **File → Open Folder** → select the **DigDown** folder.
3. Open **Main.java** and click **Run** above the `main` method.
4. Type your moves in the **Terminal** panel at the bottom.

#### Option C: Command Line (CMD / PowerShell / Terminal)

**1. Open the command line**
- **Windows:** press the **Windows key**, type `cmd`, and press **Enter**.
- **macOS:** press **Cmd + Space**, type `Terminal`, and press **Enter**.

**2. Copy the path of the DigDown folder**
- **Windows:** in File Explorer, right-click the **DigDown** folder → **Copy as path**.
- **macOS:** in Finder, right-click the **DigDown** folder, hold **Option**, and click **Copy "DigDown" as Pathname**.

**3. Go to the folder** with `cd`, then paste the path (keep the quotes in case the path has spaces):
```bash
cd "C:\Users\YourName\Downloads\DigDown"
```
> **Windows:** if the folder is on a different drive (like `D:`), use `cd /d "D:\path\to\DigDown"`.

**4. Compile** the code (turns the `.java` files into runnable `.class` files):
```bash
javac -encoding UTF-8 Main.java GameObject.java
```
If it worked, nothing is printed and new `.class` files appear in the folder.

**5. Run** the game:
```bash
java Main
```
You should see the board made of 🖼️, ⬇️ and 💣, followed by **"Choose a path:"**. Type **1**, **2** or **3** and press **Enter**. When you hit a bomb, choose **2. No** to quit.

### Troubleshooting

| Problem | Fix |
|---------|-----|
| `'java' / 'javac' is not recognized` or `command not found` | Java isn't installed or isn't on your PATH. Reinstall the JDK with "Add to PATH" checked, then **close and reopen** the terminal. |
| `text blocks are not supported` or errors near `"""` | Your JDK is too old. Install JDK 17 or newer. |
| `Could not find or load main class Main` | Run `java Main` from the same folder where you ran `javac`, and type `Main` exactly (capital M, no `.java`). |
| The board shows `?` or boxes instead of 🖼️ ⬇️ 💣 | Your terminal can't display emoji. On Windows, run `chcp 65001` first, and use **Windows Terminal** instead of the old CMD window. IntelliJ's Run window also displays them correctly. |

---

## How to Play

1. The game starts right away and shows the board.
2. Choose a direction:
    - **1. Left**
    - **2. Middle** (keep digging straight down)
    - **3. Right**
3. The board scrolls up and a new row appears at the bottom. Keep going and avoid the 💣!
4. If you hit a bomb, it's **GAME OVER**. Choose **1. Yes** to play again or **2. No** to quit.

---

## Author

**Christ Aerjil C. Dampog**, Computer Information Systems student at Finger Lakes Community College
GitHub: [@KirisutoK](https://github.com/KirisutoK)