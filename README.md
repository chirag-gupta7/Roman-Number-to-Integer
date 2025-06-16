# Roman Numeral to Integer Converter

A simple Python program that converts Roman numerals to their corresponding integer values.

## Features

- Converts standard Roman numerals (I, V, X, L, C, D, M) to integers
- Handles subtractive notation (IV, IX, XL, XC, CD, CM)
- Case-insensitive input
- Interactive command-line interface

## Usage

Run the program:

```bash
python roman_numeral.py
```

Enter a Roman numeral when prompted:

```
Enter the roman numerals you want to convert: XIV
The roman numerals you entered translates to: 14!
```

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
