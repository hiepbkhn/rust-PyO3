# Rust-PyO3 Integration

A monorepo demonstrating Python embedding (`py_sys`) and Python extension modules (`string_sum`) using PyO3.

## Overview

This repository contains two Rust projects using the PyO3 crate:

- **`py_sys/`** - Embeds a Python interpreter in a Rust binary, retrieving system info and executing Python code
- **`string_sum/`** - Builds a native Python extension module (`string_sum`) implemented in Rust

## Prerequisites

- Rust (edition 2024)
- Python 3.x with development headers (`python3-dev` on Debian/Ubuntu, `python-devel` on RHEL/Fedora)

## Projects

### py_sys

A Rust binary that embeds Python to retrieve the interpreter version and system username.

**Building:**
```bash
cd py_sys
cargo build
```

**Running:**
```bash
cargo run
```

**Output example:**
```
Hello john, I'm Python 3.12.0
```

### string_sum

A Rust library that compiles to a Python extension module (`string_sum.cpython-*.so` or `string_sum.pyd` on Windows). Provides a `sum_as_string` function that returns the sum of two numbers as a string.

**Building:**
```bash
cd string_sum
maturin develop --release
# or: maturin build --release
```

**Usage from Python:**
```python
import string_sum
result = string_sum.sum_as_string(5, 7)
print(result)  # "12"
```

**Cleaning the build:**
```bash
maturin clean
```

## Dependencies

- PyO3 `0.28.x` with `auto-initialize` feature for `py_sys`
- PyO3 `0.28.x` for `string_sum` (built as a `cdylib` crate type)

## License

MIT
