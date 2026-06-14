# Fast Character N-Gram Tokenizer

A high-performance tokenizer written in Rust and exposed to Python. This library efficiently breaks text into character-level n-grams, optimized for speed and memory usage.

## Features

*   Character n-gram generation
*   Python bindings for a fast Rust core
*   Optimized for speed and memory efficiency

## Setup

1.  Install the necessary build tools:
    ```bash
    pip install maturin
    ```
2.  Build and install the Rust core with Python bindings:
    ```bash
    maturin develop
    ```

## Usage

Run the example script to see the tokenizer in action:

```bash
python tokenizer.py
```

## License

This project is licensed under the MIT License.
