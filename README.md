# Python 101: Your Complete Beginner's Guide from Setup to Running Programs

## Introduction

Python is one of the world's most popular programming languages and is widely used in software development, data analytics, artificial intelligence, cybersecurity, automation, and scientific research. Its simple syntax and readability make it an ideal first language for beginners.

One of the biggest challenges for beginners is not writing code but setting up the tools correctly. Many new learners struggle with installing Python, configuring an editor, finding their files, and running programs successfully.

This guide focuses exclusively on getting your Python environment ready and running your first Python program. By the end of this tutorial, you will be able to install Python, configure your development environment, create Python files, and execute programs using different tools and platforms.

---

# Understanding the Python Ecosystem

Before installing anything, it is important to understand that Python itself is different from the tools used to write code.

**Python** is the interpreter that reads and executes Python code.

Tools such as:

- Visual Studio Code (VS Code)
- Jupyter Notebook
- Google Colab
- Kaggle Notebooks
- Sublime Text

are simply environments where code is written and executed.

Think of Python as the engine and VS Code, Jupyter Notebook, and Colab as different vehicles that use that engine.

---

# Installing Python

The first step is installing Python on your computer.

## Windows Installation

1. Visit the Python Downloads page:
   
   https://www.python.org/downloads/

2. Download the latest stable version.

3. Run the installer.

4. On the first screen, ensure that:

```text
Add Python to PATH
```

is checked.

5. Click:

```text
Install Now
```

6. Wait for the installation to complete.

---

# Verifying the Installation

Open **PowerShell** and run:

```powershell
python --version
```

Example output:

```text
Python 3.15.0
```

If a version number appears, Python has been installed successfully.

If you receive an error such as:

```text
'python' is not recognized as an internal or external command
```

Python was either not installed correctly or was not added to the PATH.

---

# Using the Python Interactive Shell

After installation, launch the interactive Python interpreter.

Open PowerShell and type:

```powershell
python
```

You should see something similar to:

```text
Python 3.15.0
>>>
```

This is known as the Python Interactive Shell.

Try running your first command:

```python
print("Hello World")
```

Output:

```text
Hello World
```

To exit the interpreter:

```python
quit()
```

or

```python
exit()
```

You will return to PowerShell.

---

# Essential PowerShell Commands

Before running Python files, you need to understand basic folder navigation.

## Display Current Folder

```powershell
pwd
```

Output:

```text
C:\Users\Student
```

## View Files and Folders

```powershell
dir
```

Output:

```text
Documents
Downloads
Python101
```

## Change Folder

```powershell
cd Documents
```

or

```powershell
cd Python101
```

These commands allow you to locate and execute Python programs stored on your computer.

---

# Installing Visual Studio Code

Although Python can be run directly from PowerShell, most developers write code in an editor.

Visual Studio Code (VS Code) is one of the most popular free code editors available.

Download VS Code:

https://code.visualstudio.com/

## Installation Steps

1. Download VS Code.
2. Install it.
3. Launch VS Code.
4. Open the Extensions panel.
5. Install:

   - Python (Microsoft)
   - Jupyter (Microsoft)

These extensions add Python syntax highlighting, debugging, notebook support, and code execution capabilities.

---

# Creating Your First Python Project

Create a folder named:

```text
Python101
```

Open the folder inside VS Code.

Create a new file called:

```text
main.py
```

The `.py` extension tells the computer that this is a Python file.

Enter the following code:

```python
print("Hello World")
```

Save the file:

```text
Ctrl + S
```

---

# Running a Python Program from PowerShell

After saving your file, open PowerShell.

Navigate to the folder where the file is stored.

Example:

```powershell
cd Documents\Python101
```

Run:

```powershell
python main.py
```

Output:

```text
Hello World
```

Congratulations!

You have successfully written and executed your first Python program.

---

# Running Python Programs in VS Code

VS Code provides an easier way to run programs.

1. Open your project folder.
2. Open the Python file.
3. Click **Run Python File** in the top-right corner.
4. The terminal opens automatically.
5. Your output appears below.

For example:

```python
print("Python is working!")
```

Output:

```text
Python is working!
```

---

# Running Python in Google Colab

Google Colab provides a cloud-based environment where Python code can run without local installation.

Visit:

https://colab.research.google.com

Sign in using a Google account.

Create a new notebook and run:

```python
print("Hello from Colab")
```

Press:

```text
Shift + Enter
```

Output:

```text
Hello from Colab
```

Advantages of Colab include:

- No installation required
- Free to use
- Accessible from any computer
- Automatic saving to Google Drive

---

# Running Python in Kaggle Notebooks

Another browser-based option is Kaggle Notebooks.

Visit:

https://www.kaggle.com/

After creating an account:

1. Open Notebooks.
2. Create a new notebook.
3. Enter your Python code.
4. Run cells using the provided controls.

Kaggle is especially useful when working with datasets and machine learning projects.

---

# Common Setup Problems and Solutions

## Python Command Not Found

### Error

```text
'python' is not recognized
```

### Solution

Reinstall Python and ensure:

```text
Add Python to PATH
```

is checked.

---

## Wrong Folder

### Error

```text
can't open file main.py
```

### Solution

Move into the correct folder:

```powershell
cd Python101
```

Then run:

```powershell
python main.py
```

---

## File Not Saved

### Error

Changes do not appear when running the file.

### Solution

Save the file first:

```text
Ctrl + S
```

before executing it.

---

## VS Code Cannot Find Python

### Solution

1. Press:

```text
Ctrl + Shift + P
```

2. Search:

```text
Python: Select Interpreter
```

3. Choose the installed Python version.

---

# Recommended Beginner Workflow

A practical workflow for beginners is:

1. Install Python.
2. Verify installation using:

```powershell
python --version
```

3. Install VS Code.
4. Create a project folder.
5. Create a `.py` file.
6. Write code.
7. Save using:

```text
Ctrl + S
```

8. Run using:

```powershell
python filename.py
```

9. Practice with Google Colab or Jupyter for experimentation.

---

# Conclusion

Setting up a Python development environment is the first and most important step in becoming a Python programmer. In this guide, you learned how to install Python, verify the installation, use essential PowerShell commands, create Python files, and run programs using multiple environments including VS Code, Jupyter Notebook, Google Colab, and Kaggle.

Most beginners assume programming starts with writing code. In reality, successful programming starts with understanding how to configure and use your tools effectively. Once you can confidently create, save, and run Python programs, you have built the foundation required for everything that follows.

Your next step will be learning Python fundamentals such as variables, data types, user input, operators, and basic program logic. However, before moving on, take time to practice creating folders, writing simple Python files, and running them from both VS Code and PowerShell until the process becomes second nature.

Happy coding!

---

## GitHub Repository Structure

```text
python-101-beginners-guide/
│
├── README.md
├── main.py
├── main.ipynb
```

---

## Repository README Backlink

```markdown
# Python 101: Your Complete Beginner's Guide from Setup to Running Programs

This repository contains all code samples, screenshots, and supporting resources used in the article.

Read the full article here:

[https://dev.to/maditech/python-101-your-complete-beginners-guide-from-setup-to-running-programs-1fm6]
```