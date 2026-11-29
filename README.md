# LogLens - find all your log problems fast

LogLens is a local, command-line Python script for counting records in a CSV log file for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens. It treats input CSV files as read-only and processes all data locally, never transmitting, uploading, or storing it externally.

## Requirements

Required Python version 3.10 or newer.

## Get started

Get LogLens from the GitHub website. Look for the green button and download a ZIP. Then extract it. From the program root directory, follow the steps in the next section.
See [docs/INSTALL.md](https://github.com/VincentHa1/CMPT376W_Assignment3/blob/main/docs/INSTALL.md) for more information.

## Using the program

Run the following command after you have found the correct folder:

From the repository root:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected result:

```text
Records matching ERROR: 2
```

Or omit the optional level:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected result:

```text
Records matching ALL: 6
```

To see valid command-line options:

```bash
python loglens.py --help
```

LogLens scans CSV log files and counts records by log level. The resulting output is the count of records in the CSV log file. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. LogLens expects CSV files with column headers named exactly `timestamp`, `level`, and `message`. An example can be found at [`data/sample_logs.csv`](https://github.com/VincentHa1/CMPT376W_Assignment3/blob/main/data/sample_logs.csv).

## Questions

If you encounter issues, create a GitHub issue describing the problem, including a sanitized, minimal example. Do not post private or sensitive log data publicly.
