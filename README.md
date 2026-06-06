# Python IDLE Keyboard Shortcuts Cheatsheet

A quick reference guide for useful Python IDLE shortcuts while writing, editing, running, and debugging Python programs.

> **Note:** These shortcuts are mainly for **Windows/Linux IDLE**. On some laptops, you may need to press `Fn` with function keys, for example `Fn + F5`.

---

## File Shortcuts

| Action       |           Shortcut | Description                   |
| ------------ | -----------------: | ----------------------------- |
| New file     |         `Ctrl + N` | Open a new Python editor file |
| Open file    |         `Ctrl + O` | Open an existing file         |
| Save file    |         `Ctrl + S` | Save the current file         |
| Save as      | `Ctrl + Shift + S` | Save the file with a new name |
| Close window |         `Alt + F4` | Close the current IDLE window |

---

## Run and Shell Shortcuts

| Action                   |          Shortcut | Description                               |
| ------------------------ | ----------------: | ----------------------------------------- |
| Run program / Run module | `F5` or `Fn + F5` | Run the current Python file               |
| Stop running program     |        `Ctrl + C` | Interrupt/stop a running program in Shell |
| Clear Shell screen       |        `Ctrl + L` | Clear the Python Shell screen             |
| Restart Shell            |       `Ctrl + F6` | Restart the Python Shell                  |
| Previous command         |         `Alt + P` | Show previous command in Shell history    |
| Next command             |         `Alt + N` | Show next command in Shell history        |

---

## Editing Shortcuts

| Action     |   Shortcut | Description                           |
| ---------- | ---------: | ------------------------------------- |
| Undo       | `Ctrl + Z` | Undo the last change                  |
| Redo       | `Ctrl + Y` | Redo the last undone change           |
| Cut        | `Ctrl + X` | Cut selected text                     |
| Copy       | `Ctrl + C` | Copy selected text                    |
| Paste      | `Ctrl + V` | Paste copied text                     |
| Select all | `Ctrl + A` | Select all text in the current window |
| Find       | `Ctrl + F` | Search for text                       |
| Find again |       `F3` | Repeat the previous search            |
| Replace    | `Ctrl + H` | Find and replace text                 |
| Go to line |  `Alt + G` | Jump to a specific line number        |

---

## Indentation Shortcuts

| Action                 |      Shortcut | Description                     |
| ---------------------- | ------------: | ------------------------------- |
| Indent selected lines  |         `Tab` | Move selected code to the right |
| Dedent selected lines  | `Shift + Tab` | Move selected code to the left  |
| Increase indent region |    `Ctrl + ]` | Indent a selected block of code |
| Decrease indent region |    `Ctrl + [` | Dedent a selected block of code |

---

## Commenting Shortcuts

| Action                   |  Shortcut | Description                                |
| ------------------------ | --------: | ------------------------------------------ |
| Comment selected lines   | `Alt + 3` | Add comment symbols to selected lines      |
| Uncomment selected lines | `Alt + 4` | Remove comment symbols from selected lines |

### Example

Before:

```python
print("Hello")
print("World")
```

Select both lines and press `Alt + 3`.

After:

```python
##print("Hello")
##print("World")
```

To uncomment, select the lines and press `Alt + 4`.

---

## Code Help and Smart Features

| Action                           |               Shortcut | Description                                              |
| -------------------------------- | ---------------------: | -------------------------------------------------------- |
| Autocomplete / Show completions  |         `Ctrl + Space` | Suggest code completions                                 |
| Show function call tips          | `Ctrl + Shift + Space` | Show function parameter help                             |
| Autocomplete words / Expand word |              `Alt + /` | Complete a word based on words already typed in the file |

### Example: Function Help

Type:

```python
print(
```

Then press:

```text
Ctrl + Shift + Space
```

IDLE may show help about the `print()` function parameters.

---

## Window Shortcuts

| Action                     |     Shortcut | Description                                |
| -------------------------- | -----------: | ------------------------------------------ |
| Cycle through IDLE windows | `Ctrl + Tab` | Move between open IDLE windows             |
| Zoom/restore window height |    `Alt + 2` | Toggle window height in IDLE, if supported |

---

## Most Useful Shortcuts to Remember First

| Purpose                  |               Shortcut |
| ------------------------ | ---------------------: |
| Run program              |      `F5` or `Fn + F5` |
| Stop program             |             `Ctrl + C` |
| New file                 |             `Ctrl + N` |
| Open file                |             `Ctrl + O` |
| Save file                |             `Ctrl + S` |
| Find text                |             `Ctrl + F` |
| Go to line               |              `Alt + G` |
| Comment selected lines   |              `Alt + 3` |
| Uncomment selected lines |              `Alt + 4` |
| Autocomplete             |         `Ctrl + Space` |
| Function help            | `Ctrl + Shift + Space` |
| Clear Shell              |             `Ctrl + L` |

---

## Tips for Beginners

* Always save your file before running it.
* Use `F5` to run the program from the editor window.
* Use `Ctrl + C` if your program gets stuck in an infinite loop.
* Use `Alt + 3` and `Alt + 4` to quickly comment or uncomment multiple lines.
* Use `Ctrl + Space` when you forget a variable, function, or module name.
* Use `Ctrl + Shift + Space` after typing a function name and `(` to see help for that function.
* Use meaningful file names like `assignment2.py`, `calculator.py`, or `main.py`.

---

## Example Python Program

```python
def greet(name):
    print("Hello,", name)

greet("Python IDLE User")
```

Run this file using:

```text
F5
```

or on some laptops:

```text
Fn + F5
```
