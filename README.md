# Scientific Calculator & Math Assistant

A Python desktop application built with Tkinter that combines scientific calculations, programmer utilities, graph plotting, mathematical problem solving, unit conversion, matrix operations, and statistics in one interface.

## Features

### Scientific and programmer calculator
- Scientific expressions and common mathematical functions.
- DEG, RAD, and GRAD angle modes.
- Decimal, hexadecimal, octal, and binary number representations.
- Memory operations and expression history.
- Implicit multiplication and percentage handling.
- Number-theory helpers, including prime checks, factors, and Fibonacci values.

### Interactive graphing
- Plot functions such as `f(x)` and `g(x)`.
- Zoom and pan around the graph.
- Display coordinates and an adaptive grid.
- Plot multiple curves and use graph presets.
- Detect and mark candidate roots.

### Math Assistant
- Local mathematical problem-solving for supported algebra, calculus, geometry, and finance queries.
- Optional cloud-provider integrations through configured API credentials.
- Fallback to the local solver when a cloud provider is unavailable.
- Insert supported results into the calculator or grapher.

### Additional tools
- Unit conversion across multiple categories.
- Reference table of physical and astronomical constants.
- 2×2 and 3×3 matrix operations, including determinant, inverse, transpose, and multiplication.
- Descriptive statistics and linear regression.

## Technology

- Python 3
- Tkinter
- Python standard library modules including `math`, `ast`, `re`, `json`, and `urllib`
- `unittest` for the test suite

The local calculation features do not require third-party Python packages. Cloud AI functionality requires a supported provider API key and an internet connection.

## Project structure

```text
.
├── calculator.py          # Desktop application and tab interface
├── engine/
│   ├── calc_core.py       # Expression, matrix, and statistics engines
│   ├── ai_engine.py       # Local solver and cloud AI integration
│   ├── grapher.py         # Interactive graph canvas
│   └── converters.py      # Unit conversion and constants
├── tests/
│   └── test_calculator.py # Automated unit tests
└── README.md
```

## Run locally

### Prerequisites

- Python 3
- Tkinter support in the Python installation

### Setup

```bash
git clone https://github.com/Shrenish/Modern-Scientific-Calculator-.git
cd Modern-Scientific-Calculator-
python calculator.py
```

The application opens in a desktop window. On some Linux distributions, Tkinter must be installed separately through the system package manager.

## Run tests

```bash
python -m unittest tests/test_calculator.py
```

The repository contains 23 unit tests covering the calculation engine, angle modes, matrix operations, statistics, conversions, local solver cases, and graph-expression compilation.

## API credentials

The offline mathematical solver does not require an API key. Cloud AI integrations require credentials for the selected provider. Configure them through the application's settings interface and keep them out of source control.

## Notes

This is a desktop application, not a hosted web calculator. The repository's source code and tests define the supported behaviour.
