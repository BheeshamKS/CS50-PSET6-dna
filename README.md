# CS50 Problem Set 6 - DNA

This repository contains my solution for the "DNA" problem from Harvard's CS50 course. The program implements a DNA profiler that identifies a person based on their DNA sequence using Short Tandem Repeats (STRs).

## Files

`dna.py` : The main Python script that calculates STR counts and matches them against a database.

`databases/` : Directory containing CSV files (e.g., `small.csv`, `large.csv`) which store the STR counts for various individuals.

`sequences/` : Directory containing text files (e.g., `1.txt`, `2.txt`) representing DNA sequences to be identified.

## Description

The program mimics the functionality of forensic DNA profiling software. It matches a DNA sequence to an individual by counting the maximum number of times specific nucleotide sequences (STRs) repeat consecutively.

The program follows these steps:

- Argument Validation: Checks that the user provided exactly two command-line arguments (database filename and sequence filename).
- Load Database: Reads the CSV file into memory, storing the names and the specific STR sequences (e.g., AGATC, AATG) that need to be counted.
- Load Sequence: Reads the DNA sequence text file into a string.
- STR Analysis: For every STR found in the CSV header, the program computes the longest run of consecutive repeats of that STR within the DNA sequence.
- Matching: It compares the computed STR counts against each individual in the database.
- Output: If a match is found (all STR counts match exactly), the name is printed. Otherwise, it prints "No match".

## Output Behavior

Match: Prints the name of the individual (e.g., `Lavender`).

No Match: Prints `No match` if the STR counts do not perfectly align with anyone in the database.

Example Run

```bash
$ python dna.py databases/large.csv sequences/5.txt
Lavender
```

## How to Run

Run the script by providing the path to the database file and the path to the DNA sequence file:

```bash
python dna.py databases/large.csv sequences/5.txt
```
