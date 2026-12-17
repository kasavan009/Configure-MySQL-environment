# Task 12 – Set Up IntelliJ IDEA (Community) for Java

## What I did
I installed IntelliJ IDEA Community Edition from the official JetBrains website, set the JDK, created a Java project, ran a small program and used the debugger. The project is a **student mark calculator** (`src/Main.java`) with input checks.

> Eclipse users: the steps are the same idea (install, set the JDK, create a project, run, debug).

## Versions
- IntelliJ IDEA: `WRITE VERSION (Help > About)`
- JDK: `WRITE VERSION (File > Project Structure > SDK)`
- OS: `WRITE YOUR OS, e.g. Windows 11`

## Steps
1. Opened the official site https://www.jetbrains.com/idea/download and downloaded **IntelliJ IDEA Community Edition**.
2. Ran the installer with the default options and opened the IDE.
3. Checked that a JDK is installed (`java -version`, `javac -version`).
4. Clicked **New Project**, chose **Java**, selected my JDK and named the project.
5. Created `Main.java` in the `src` folder and pasted my program.
6. Ran it with the green **Run** button. The output appeared in the Run window.
7. Tested the input checks by typing a letter and a mark above 100. The program showed clear messages.
8. Used the **debugger**:
   - clicked the line gutter next to `total += marks[i];` to add a breakpoint
   - clicked **Debug**, then used **Step Over** (F8) and watched `total` and `i` in the Variables panel
9. Added a `.gitignore` for `.idea/`, `out/`, `*.class` and `.env`, then pushed to GitHub.

## What the program does
- Asks for 3 marks (Maths, Science, English)
- Rejects text and numbers outside 0 to 100 with an error message
- Prints the average and a grade

Example run: marks 85, 72, 90 → **Average 82.33, Grade A**

## Screenshots
| What it proves | Screenshot |
|---|---|
| IntelliJ version in Help > About | ![about](screenshots/1-about-version.png) |
| JDK set in Project Structure | ![sdk](screenshots/2-project-sdk.png) |
| Program running in the Run window | ![run](screenshots/3-run-output.png) |
| Error messages for wrong input | ![errors](screenshots/4-input-errors.png) |
| Debugger stopped at a breakpoint, with Variables panel | ![debug](screenshots/5-debugger.png) |

## Problems I faced
`WRITE ONE REAL PROBLEM AND HOW YOU FIXED IT, e.g. "No JDK found" -> I installed JDK 21 and chose it in Project Structure. Or "red underline on System" -> SDK was not set.`

## What I learned
- The debugger shows values line by line, so it finds bugs faster than guessing with print statements.
- Developer tools should be downloaded only from the official website.
- A project needs the right SDK (JDK) selected before it can run.
- `.idea/` and `out/` should not be pushed to GitHub.

## Security note
No passwords or API keys are in this repo.
