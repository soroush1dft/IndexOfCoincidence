# IndexOfCoincidence

A Jupyter notebook that breaks the Vigenère cipher with the index of coincidence. It finds the length of the key, then the key itself, and then decrypts the ciphertext.

## What is inside

| File | What it does |
|---|---|
| `Cryptanalysis_Vigenere_cipher (2).ipynb` | The whole attack in one notebook, with short explanations between the code cells. |

## How it works

1. **Key length.** For every possible length from 1 to `MAX_KEY_LEN`, the ciphertext is split into columns, so that all letters of one column were encrypted with the same key letter. The notebook computes the index of coincidence of each column and takes the average. It chooses the length with the highest average: with the right length each column looks like normal English, and English has a higher index of coincidence than mixed-up text.
2. **Key.** Each column is now a simple shift cipher. For each column the notebook tries all 26 shifts and keeps the one that scores best against a table of English letter frequencies.
3. **Decryption.** The ciphertext is shifted back with the key that was found.

The notebook also draws the letter frequencies of the ciphertext and of English as bar charts.

## Example in the notebook

The saved run uses a ciphertext of 290 letters from a course exercise and `MAX_KEY_LEN = 7`. The output shows the average index of coincidence for each length, the chosen key length (6), the key that was found (`WTPOOH`) and the English plaintext.

## How to use it

1. Open the notebook in Jupyter or Google Colab.
2. Put your ciphertext into `Ciphertext_Exercise3` and set `MAX_KEY_LEN` to the longest key you want to test.
3. Run all cells.

You need Python 3 with NumPy and matplotlib.

## Limits

- The ciphertext must contain only the capital letters A to Z, with no spaces or punctuation.
- The letter statistics are for English, and the text has to be long enough for them to work.
- The last few letters of the text (up to one key length) are left out of the decryption.

## Status

This was an exercise in a cryptography course in December 2023, written together with a fellow student (both names are in the notebook). It is finished and not maintained.
