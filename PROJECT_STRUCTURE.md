# Project Structure

```
Python-GK-Quiz/
├── main.py               # Application entry point and all program logic
├── README.md              # Project documentation
├── LICENSE                # MIT License
├── .gitignore             # Files and folders excluded from version control
├── PROJECT_STRUCTURE.md   # This file
└── screenshots/           # Real terminal screenshots used in README.md
    ├── home.png              # Main menu on program start
    ├── quiz-rules.png        # "View Quiz Rules" output
    ├── quiz-start.png        # First question of a new quiz session
    ├── correct-answer.png    # Correct-answer feedback
    ├── wrong-answer.png      # Incorrect-answer feedback
    ├── score-summary.png     # "View Score Summary" output
    ├── play-again.png        # "Play Again" starting a new session
    ├── invalid-input.png     # Invalid menu choice handling
    └── exit.png              # Program exit message
```

## File Descriptions

- **main.py** — The complete quiz application. Contains the question bank,
  menu display, quiz logic, answer validation, and the main program loop.
  Built entirely with Core Python (functions, loops, conditionals, lists,
  dictionaries, the `random` module, and exception handling). No external
  libraries, GUI frameworks, databases, or classes are used.
- **README.md** — Full project documentation, including features, setup
  instructions, program flow, and screenshots.
- **LICENSE** — MIT License governing use of this project.
- **.gitignore** — Standard Python ignore rules (caches, virtual
  environments, IDE files, etc.).
- **PROJECT_STRUCTURE.md** — Overview of the repository layout.
- **screenshots/** — PNG screenshots captured from real, executed runs
  of `main.py`, referenced by `README.md`.

## How to Run

```bash
python3 main.py
```

## Menu Options

1. **Start Quiz** — Begin a new quiz session of 5 randomly selected
   questions.
2. **View Quiz Rules** — Display the rules for answering questions.
3. **View Score Summary** — Show scores for all quiz sessions played in
   the current run.
4. **Play Again** — Start another quiz session immediately.
5. **Exit** — Close the application.
