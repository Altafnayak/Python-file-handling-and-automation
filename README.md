# Python File Handling and Automation

This repository contains a Python project focused on understanding file handling operations, automated file processing workflows, and robust exception handling in Python.

## Project Structure

The project has the following layout:
- `Python file handling, automation.py`: The main Python script demonstrating text and CSV file reading/writing, renaming, moving, and deleting, with try-except blocks.
- `workspace/`: The automation work directory.
  - `incoming/`: Folder simulating where new files "arrive" for processing.
  - `archive/`: Folder where processed files are archived.
  - `automation_log.txt`: Accumulative log file capturing all operations with timestamps.

## Features Covered

1. **Text File Handling**:
   - Creating/writing a sample text file using context managers (`with` statement).
   - Reading text file content and printing it to the console.
2. **CSV File Handling**:
   - Writing CSV files with proper header and row formatting using the built-in `csv` module.
   - Reading CSV files row-by-row with error checks.
3. **Automation Logic**:
   - Renaming files using `os.rename`.
   - Moving processed files from incoming to archive directories using `shutil.move`.
   - Deleting files using `os.remove`.
4. **Exception/Error Handling**:
   - Graceful recovery when files are missing (`FileNotFoundError`).
   - Logging and warning instead of crashing on IO or OS issues.
5. **Logger Implementation**:
   - Simple console and file logging with custom formatting and timestamps.

## Prerequisites

- Python 3.x

## How to Run

Clone the repository and run the main script from your terminal:

```bash
python "Python file handling, automation.py"
```

After running, check `workspace/automation_log.txt` to see the generated log entries.
