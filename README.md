# Roman Numeral to Integer Converter

A simple Python program that converts Roman numerals to their corresponding integer values.

## Features

- Converts standard Roman numerals (I, V, X, L, C, D, M) to integers
- Handles subtractive notation (IV, IX, XL, XC, CD, CM)
- Case-insensitive input
- Interactive command-line interface

## Usage

Run the examples from the folder containing `roman_numeral.py`. No dependency
installation is needed. If your Python command is `python3` rather than
`python`, use that command instead.

### Interactive prompt

```bash
python roman_numeral.py
```

Enter a Roman numeral when prompted:

```
Enter the roman numerals you want to convert: XIV
The roman numerals you entered translates to: 14!
```

### Pass a value without typing at the prompt

The program reads from standard input. For example, on Bash or another
POSIX shell:

```bash
printf '%s\n' mcmxciv | python roman_numeral.py
```

In PowerShell:

```powershell
'mcmxciv' | python roman_numeral.py
```

Both print the conversion result `1994` after the prompt.

### Use the converter from Python

```python
from roman_numeral import roman_to_int

print(roman_to_int("mcmxciv"))  # 1994
print(roman_to_int("XLII"))     # 42
```

Importing the function does not start the prompt.

## Roman Numeral Rules

| Symbol | Value |
|--------|-------|
| I      | 1     |
| V      | 5     |
| X      | 10    |
| L      | 50    |
| C      | 100   |
| D      | 500   |
| M      | 1000  |

### Subtractive Notation
- IV = 4
- IX = 9
- XL = 40
- XC = 90
- CD = 400
- CM = 900

## Examples

- `III` → 3
- `IV` → 4
- `IX` → 9
- `MCMXC` → 1990
- `MMXXIII` → 2023

## Requirements

- Python 3.x

## License

This project is open source and available under the [MIT License](LICENSE).
