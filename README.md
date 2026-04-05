# Number Conversion Tool

A clean, interactive web app for converting numbers between common number systems:

- Decimal (Base 10)
- Binary (Base 2)
- Octal (Base 8)
- Hexadecimal (Base 16)

Built as Assignment 3 by Umaima Shahzad.

## Live Project Structure

```text
.
├── Assignment3_NumberConversion.html
└── README.md
```

## Features

- Convert from any selected base to all major bases instantly
- Input validation based on selected number system
- Friendly error handling for invalid values
- Keyboard support (press Enter to convert)
- Built-in quick reference table for values 0-15
- Responsive, modern single-page UI

## How It Works

1. Enter a number in the input field.
2. Select the input base (2, 8, 10, or 16).
3. Click **Convert Number** (or press Enter).
4. View converted values in decimal, binary, octal, and hexadecimal.

## Run Locally

No build tools or dependencies are required.

1. Download or clone the repository.
2. Open `Assignment3_NumberConversion.html` in any modern browser.

## Input Rules

- **Binary (Base 2):** only `0` and `1`
- **Octal (Base 8):** digits `0-7`
- **Decimal (Base 10):** digits `0-9`
- **Hexadecimal (Base 16):** digits `0-9` and letters `A-F`

## Example Conversions

- Input: `255` (Decimal) → Binary: `11111111`, Octal: `377`, Hex: `FF`
- Input: `1010` (Binary) → Decimal: `10`, Octal: `12`, Hex: `A`
- Input: `FF` (Hexadecimal) → Decimal: `255`, Binary: `11111111`, Octal: `377`

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript (ES6)

## Learning Outcomes

This assignment demonstrates:

- Practical understanding of number systems
- Base conversion logic using JavaScript
- User input validation with regular expressions
- DOM manipulation for dynamic UI updates

## Author

**Umaima Shahzad**  
Assignment 3: Data Conversions

## License

This project is for educational use.
