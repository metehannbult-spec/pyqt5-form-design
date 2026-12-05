# PyQt5 – First Form Design

A simple desktop form built with **PyQt5**. The focus of this project is the user interface: getting to know the core widgets and learning how to position them in a window.

## Features

- Two text input fields (first name and last name) with descriptive labels
- A **Save** button that reads the input and displays it in a label
- A custom window title, size and icon
- Tooltips that appear when hovering over elements

## How it works

| Method | Purpose |
|---|---|
| `move()` / `resize()` | Position and size each widget in the window |
| `setWindowTitle()` | Sets the window title |
| `setGeometry()` | Sets the initial window size and position |
| `setWindowIcon()` | Adds an application icon |
| `setToolTip()` | Shows a hint on mouse hover |
| `clicked.connect()` | Connects the button to a function (signal–slot) |
| `QLineEdit.text()` | Reads the user’s input |
| `QLabel.setText()` | Displays the result |

## What I learned

How widgets are created, added to a window, resized, and how user interactions are handled with PyQt5’s signal–slot mechanism.

## Next steps

Make the interface more dynamic with additional widgets, **layouts** and **input validation** — harder, but more fun.

## Tech stack

Python · PyQt5
