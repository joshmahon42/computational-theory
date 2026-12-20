# Computational Theory - SHA-256

## Overview

This repository contains an implementation of the SHA-256 cryptographic hash algorithm, developed in Python.

The implementation follows the Secure Hash Standard (FIPS 180-4) and explores the algorithm through its individual parts, including bitwise operations, message padding, message parsing and the compression function. These components are then combined to generate and verify complete SHA-256 hash digests.

The Jupyter Notebook presents the explanations, code, demonstrations and tests for each stage of the implementation.

## Repository Contents

- `problems.ipynb` - Jupyter Notebook containing the explanations, implementations, demonstrations and tests for each problem.
- `requirements.txt` - Lists the Python packages required to run the notebook.
- `data/sha256_round_constants.txt` - Contains the SHA-256 round constants used in the implementation.
- `AGENTS.md` - Contains project-specific instructions.

## Requirements

- Python 3
- Jupyter Notebook
- NumPy

Install the required packages using:

```bash
pip install -r requirements.txt
```

## Running the Notebook

1. Clone the repository:

   ```bash
   git clone https://github.com/joshmahon42/computational-theory.git
   ```

2. Navigate into the project directory:

   ```bash
   cd computational-theory
   ```

3. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Open the notebook:

   ```bash
   jupyter notebook problems.ipynb
   ```

5. Run the cells from top to bottom to reproduce the demonstrations and tests.

## Verification

The SHA-256 implementation is tested against Python's built-in `hashlib` library. Tests cover known digest values, different message lengths, padding boundaries, multi-block messages and invalid input types.

## References

- NIST. *Secure Hash Standard*, FIPS PUB 180-4. [https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf](https://nvlpubs.nist.gov/nistpubs/FIPS/NIST.FIPS.180-4.pdf)
- OpenAI. *ChatGPT*. Used to assist with code checking and improvements to the grammar and structure of the notebook.