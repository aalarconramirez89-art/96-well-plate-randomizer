# 🧪 Smart 96-Well Plate Generator

A Python-based CLI tool designed to automate and optimize the design of 96-well plate layouts for biological assays (such as RT-QuIC, ELISA, etc.). 

This script uses a custom pseudo-randomization algorithm to ensure maximum spatial separation between technical replicates, reducing the impact of edge effects or localized plate anomalies. The final layout is automatically exported as a fully formatted, color-coded Excel file.

## ✨ Key Features
*   **Pseudo-Randomized Distribution:** An advanced algorithm that prevents identical replicates from being placed in adjacent wells.
*   **Assay Flexibility:** Supports both serial dilutions and standard sample groupings (e.g., WT, tau, blank controls).
*   **Interactive CLI:** Easy-to-use command-line interface to configure replicates, sample names, and dilution steps on the fly.
*   **Automated Excel Export:** Generates ready-to-print Excel files using `openpyxl` with custom color gradients, borders, and centralized alignment for easy visual tracking.

## 🚀 How it Works
1. Run the script and select your assay type (Dilutions or Samples).
2. Input the number of replicates (1-6) and your sample parameters.
3. The script will generate a preview matrix in the terminal.
4. If accepted, it exports a formatted template to your specified directory, automatically avoiding overlapping with open files.

## 🛠️ Dependencies
*   `pandas`
*   `openpyxl`
