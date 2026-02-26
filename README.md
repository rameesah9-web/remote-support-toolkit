
# Remote Support Command Toolkit

A simple Python menu tool + cheat sheet I created to practise common Windows troubleshooting commands used in real IT helpdesk and remote support scenarios.

## Why I Built This
As part of my self-taught portfolio for Level 3 IT Apprenticeships (e.g., Information Communications Technician, Technical Support, IT Solutions Technician).  
It demonstrates:
- Ability to create user-friendly tools for support tasks
- Knowledge of standard Windows diagnostic/repair commands
- Structured documentation for guiding users remotely
- Safe, non-destructive command execution

## Features
- Interactive menu to run frequent helpdesk commands
- Captures and displays output (stdout + errors)
- Includes a printable Markdown cheat sheet with explanations
- Uses only built-in Python modules (subprocess)

## How to Run
1. Make sure Python is installed (3.8+ recommended)
2. Clone or download this repo
3. Open terminal/command prompt in the folder
4. Run:  python support_tool.py

5. Choose a number from the menu (1–6) to run commands safely

## Example Output
Screenshot of the menu and running a command (ipconfig /all):
<img width="1059" height="665" alt="image" src="https://github.com/user-attachments/assets/d33293d8-f78e-46a7-a7cf-b387868e2736" />

<img width="996" height="733" alt="image" src="https://github.com/user-attachments/assets/2316b859-af9f-40f5-b885-065c6ac30fec" />


(Shows the menu options and real command results)

## Included Files
- `support_tool.py` → The main Python script with the interactive menu<img 

- `commands.md` → Cheat sheet with common commands, explanations and when to use them

## Tech Used
- Python 3 (standard library: subprocess for running system commands)
- No external packages required
- Markdown for documentation

## What I Learned
- Safely executing system commands from Python
- Capturing and displaying output/errors
- Organising support knowledge into a quick-reference format
- Creating tools that simulate real remote assistance workflows

  
[support_tool.py](https://github.com/user-attachments/files/25589554/support_tool.py)
[commands.md](https://github.com/user-attachments/files/25589553/commands.md)
