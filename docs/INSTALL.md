# How to install LogLens and use it

Instructions are for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens. The software runs on every machine with Python 3.10 or newer.

## Requirements

* Python 3.10 or newer
* A CSV file containing logs from your computer or a work system.

## Getting the program

Get LogLens from the GitHub website. Look for the green button and download a ZIP. Then extract it. Locate and navigate to the root directory where the loglens.py file is located. Once downloaded, locate the location of LogLens.py in your terminal and follow the next steps for more information

## Running a check

First, take a CSV file from your logging system and put it in the project directory. Expected CSV file column names are exactly `timestamp`, `level`, and `message`, or the tool might fail. Running it is easy:

```bash
python loglens.py --file data/sample_logs.csv`
```

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level ERROR`. The resulting output is the counting record in a CSV log file. Example data can be found at [`data/sample_logs.csv`](https://github.com/VincentHa1/CMPT376W_Assignment3/blob/main/data/sample_logs.csv).

## Troubleshooting

If you see a "file not found" error, make sure loglens.py and the CSV log file are in the correct directory and try again. If the software complains about the CSV, check that the CSV file contains the column names `timestamp`, `level`, and `message`. If problems persist, open a GitHub issue with a description of the problem and a sanitized, minimal example. Do not post private or sensitive log data publicly.
