# CMate

CMate is a browser-based tool that helps computer science students learn C. Write a program, run it, and watch what each line does. There is nothing to install.

## Features

- **VS Code-style editor** with line numbers and a dark theme
- **Terminal input**: type one value, press Enter, then type the next
- **Live trace**: step forward, step back or play the program, with each variable shown as a memory box
- **Explain code**: a plain-language note for each line, and the variables read from the user
- **Examples**: sum of 5 numbers, add two numbers, even or odd, factorial
- **Practice**: 7 problems with hidden answers
- **My programs**: name, save, open and delete your own files

## How to use

1. Pick an example or click **New file**.
2. Click **▶ Run**, or type your first input in the Terminal and press Enter.
3. Open **Live trace** to follow the program line by line.
4. Click **Save** (or press Ctrl+S / Cmd+S) to keep your code.

## Supported C

- Types: `int`, `float`, `double`, `char`, `long`
- One-dimensional arrays
- `if`/`else`, `for`, `while`, `do while`, `break`, `continue`, `return`
- Functions and recursion
- `printf` and `scanf`

## Limitations

CMate runs a beginner subset of C with its own interpreter written in JavaScript. It is not a full compiler such as GCC.

- Pointers, structs, unions, `switch` and two-dimensional arrays are not supported.
- `#define` macros and library functions other than `printf` and `scanf` do not work.
- Results can differ from a real compiler, so test important programs with GCC.
- Very long or endless programs are stopped automatically.

## Run it locally

Download `index.html` and open it in a modern web browser.

## Publish with GitHub Pages

1. Upload `index.html` and `README.md` to a public repository.
2. Go to **Settings > Pages**.
3. Choose **Deploy from a branch**, then **main** and **/ (root)**, and save.

## Privacy

Saved programs stay in your browser's local storage. Clearing browser data removes them.
