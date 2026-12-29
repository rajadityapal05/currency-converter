# Currency Converter

A simple command-line Python application that converts an amount in Indian Rupees (INR) into US Dollars (USD), Euros (EUR), or British Pounds (GBP).

## Features

- Convert INR into USD, EUR, and GBP.
- Display converted amounts with the correct currency symbol.
- Validate numeric input and reject negative amounts.
- Perform multiple conversions in one session.
- Use a simple menu-driven terminal interface.

## Technologies Used

- Python 3
- Python standard library
- Functions, dictionaries, loops, and conditional statements
- Exception handling

## Exchange Rates

The application uses fixed exchange-rate values stored in the `RATES` dictionary in `currency_converter.py`. These values are examples and are not fetched from a live currency-rate service. Update them in the source code when you want to use different rates.

## Requirements

- Python 3 installed on your computer.
- No third-party Python packages are required.

## How to Run

1. Clone or download this repository.
2. Open a terminal in the project folder.
3. Run:

```bash
python currency_converter.py
```

On some systems, use `python3 currency_converter.py` instead.

## How to Use

1. Enter the amount in INR.
2. Select USD, EUR, or GBP from the menu.
3. View the converted amount.
4. Choose whether to perform another conversion or exit.

## Project Structure

```text
currency-converter/
├── README.md
├── currency_converter.py
└── .gitignore
```

## Future Improvements

- Retrieve exchange rates from a live currency API.
- Allow conversion between additional currencies.
- Add automated tests for the conversion function.

## License

No license has been specified for this project.
