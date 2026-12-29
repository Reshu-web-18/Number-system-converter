Live : https://reshu-web-18.github.io/Number-system-converter/
# Number-system-converter
# Number System Converter

A menu-driven C program that converts whole numbers between Decimal, Binary, Octal and Hexadecimal.

## Features

- 12 conversion options between the four number systems
- Separate functions for each conversion
- Menu options to continue, return to the main menu or exit

## Menu

| Choice | Conversion |
| --- | --- |
| 1 | Decimal to Binary |
| 2 | Decimal to Octal |
| 3 | Decimal to Hexadecimal |
| 4 | Binary to Decimal |
| 5 | Binary to Octal |
| 6 | Binary to Hexadecimal |
| 7 | Octal to Decimal |
| 8 | Octal to Binary |
| 9 | Octal to Hexadecimal |
| A | Hexadecimal to Decimal |
| B | Hexadecimal to Binary |
| C | Hexadecimal to Octal |
| E | Exit |

## Requirements

- A C compiler with support for `conio.h`, `getch()`, `strrev()` and `strupr()`.
- The program uses `system("cls")` for a Windows console.
- Compiler support varies for these nonstandard functions.

## How to run

1. Save the source code as `number_converter.c`.
2. Open it in a compatible C development environment.
3. Compile and run the program.
4. Select a menu option and enter a number in the requested base.
5. Use `1` to continue, `2` for the main menu or `3` to exit.

## Example conversions

- Decimal `10` to Binary `1010`
- Decimal `15` to Hexadecimal `F`
- Octal `17` to Decimal `15`

## Number systems

| System | Base | Digits |
| --- | --- | --- |
| Binary | 2 | 0–1 |
| Octal | 8 | 0–7 |
| Decimal | 10 | 0–9 |
| Hexadecimal | 16 | 0–9, A–F |

## Project files

```text
Number-System-Converter/
├── number_converter.c
└── README.md
```

The program expects valid digits for the selected base. Its current implementation does not validate all inputs or handle every zero and large-number case.
