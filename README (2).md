# Personal Journal Manager

A simple command-line Personal Journal Manager implemented as a Python script / Jupyter notebook.  
It stores journal entries in a plain text file (default: `personal_journal.txt`) and provides interactive options to add, view, search, and remove entries.

---

## Features
- Add timestamped journal entries.
- View all entries in the journal file.
- Search entries by keyword (case-insensitive).
- Delete all entries (clears the journal file).
- Uses a single plain text file for storage so entries are portable and easy to back up.

---

## Files
- `pr.6 file operator.ipynb` — the provided Jupyter notebook containing the `JournalManager` class and a `main()` interactive CLI loop that drives the application.

---

## Requirements
- Python 3.7+ (any modern Python 3 is fine)
- Standard library only (no external pip packages required)
  - The script uses modules from the Python standard library such as `os` and `datetime`.

---

## How to run

### From the notebook
1. Open `pr.6 file operator.ipynb` in Jupyter Notebook / JupyterLab.
2. Run the cells. The interactive `main()` function presents a text menu in the notebook output.

### From a terminal (convert to `.py`)
1. If you prefer to run as a script, export or copy the notebook's code to a Python file, e.g. `journal.py`.
2. Run:
```bash
python journal.py
```
3. Follow the on-screen menu to add, view, search, or delete entries.

---

## Usage (menu)
Typical menu options implemented by `main()`:
1. Add a new entry — prompts for text and saves it with a timestamp.
2. View all entries — prints the contents of the journal file.
3. Search entries — enter a keyword to find matching lines.
4. Delete all entries — clears the journal file (use with caution).
5. Exit — quits the application.

Each entry is recorded with a timestamp in the format: `[YYYY-MM-DD HH:MM:SS]`.

---

## Notes & Recommendations
- The default filename is `personal_journal.txt`. You can change it by passing a different filename when instantiating `JournalManager`.
- Because the journal is stored as plain text, consider file permissions or encryption if you store sensitive information.
- If you want richer features (tags, encryption, export to JSON/CSV), consider extending the `JournalManager` class or migrating storage to a small database.

---

## Example
Add an entry:
```
> Select option: 1
Enter your journal entry:
Had a great walk in the rain — felt refreshed.
```
Resulting line in `personal_journal.txt`:
```
[2025-10-15 14:32:10] Had a great walk in the rain — felt refreshed.
```

---

## License
MIT License — feel free to reuse and modify.

---
