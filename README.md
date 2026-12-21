# 🐧 Linux Assignments

My Linux coursework at **Dezyne École College** (BCA, Semester 1): basic terminal commands, file handling and Bash shell scripts, plus a terminal-style web page that shows every assignment with its question, command or script, and output.

**🌐 Live demo:**

---

## 📚 Assignments

| No. | Topic | Type |
|-----|-------|------|
| 1 | Directories, files, hidden files (23 questions) | Commands |
| 2 | Cat, sort, alias, wc, grep, date, gzip, expr, factor (parts a, b, c… counted as separate entries) | Commands |
| 3 | Sum of the digits of a three-digit number | Script |
| 4 | Total marks and percentage of 3 subjects | Script |
| 5 | Largest of two numbers | Script |
| 6 | Difference between eldest and youngest of three ages | Script |
| 7 | Calculator using `case` | Script |
| 8 | Factorial of a number | Script |
| 9 | Reverse of a number | Script |
| 10 | Sort 10 numbers (bubble sort with arrays) | Script |
| 11 | Count prime numbers among 10 inputs | Script |
| 12 | Concatenate two strings | Script |
| 13 | Convert a string to upper and lower case | Script |
| 14 | Armstrong number check | Script |

---

## 🗂️ Project Structure

```
Linux-Assignments/
├── Assignments/              # Bash scripts for assignments 3–14
│   ├── Assi3.sh
│   └── ...
├── Linux-Assignments-Web-Page/
│   ├── index.html            # Page structure
│   ├── style.css             # Terminal theme (neon green on dark)
│   ├── script.js             # Dock, window and question logic
│   └── data.js               # All questions, commands and outputs
└── Jaislin Kotwani Linux Assignments.pdf   # Written assignments with screenshots
```

---

## 🌐 The Web Page

A Linux-desktop style page with a terminal look:

- **Dock** at the bottom with hexagon buttons 1–14, one per assignment
- **Terminal window** that opens when you pick an assignment (draggable by its title bar)
- **Sidebar** with Q1, Q2… buttons for assignments 1 and 2
- **Command or script box** and **output box** for each question
- Works on phones too

### Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
cd Linux-Assignments-Web-Page
python3 -m http.server 8000
# visit http://localhost:8000
```

### Add or edit a question

Everything lives in `data.js`. The page updates itself.

```js
{
  "n": "Q5",                                  // button label (leave out for scripts)
  "q": "5. Verify that you are in adir.",     // the question
  "label": "Command",                         // "Command" or "Script"
  "cmd": "pwd",                               // use \n for new lines
  "out": "/c/Users/user/adir"                 // use "(no output)" if there is none
}
```

Each assignment looks like `{ "title": "Assignment 3", "items": [ ...questions ] }`. Assignments with more than one item automatically get the sidebar.

### Change the colours

The colours are at the top of `style.css`:

```css
:root {
  --accent: #39ff88;   /* main neon colour */
  --bg: #070b10;       /* page background */
  --panel: #0d141c;    /* boxes and windows */
}
```

### Deploy to Firebase

```bash
npm install -g firebase-tools
firebase login
firebase deploy --only hosting
```

---

## 🚀 Running the Scripts

You need a Linux, macOS or WSL terminal, or Git Bash on Windows.

```bash
git clone https://github.com/priyanshjain08/Linux-Assignments.git
cd Linux-Assignments/Assignments
chmod +x Assi8.sh
./Assi8.sh
```

Or run a script directly:

```bash
bash Assi8.sh
```

Example:

```text
$ bash Assi8.sh
Enter a Number
5
Factorial of 5 is 120
```

> If a script was written on Windows and shows errors like `$'\r': command not found`, remove the Windows line endings:
> ```bash
> sed -i 's/\r$//' *.sh
> ```

---

## 🧠 Concepts Covered

- Navigation and file management (`pwd`, `ls`, `cd`, `mkdir`, `cp`, `mv`, `rm`)
- Text tools (`cat`, `sort`, `grep`, `wc`, `head`) and `alias`
- `date` formats, `gzip`, `expr`, `factor`
- Shell scripting: `read`, `$(( ))`, `if / elif / else`, `case`, `while`, `for`
- Arrays, bubble sort and string handling

---

## 🛠️ Tech Stack

Bash · HTML · CSS · JavaScript · Firebase Hosting

---

## 👤 Author

**Jaislin Kotwani**

