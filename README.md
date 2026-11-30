
## Installation

You need a Linux environment (like Ubuntu, WSL, or GitHub Codespaces) with `gcc`, `make`, and `ldd`:

```bash
sudo apt update && sudo apt install -y build-essential
```

Clone the repository:

```bash
git clone https://github.com/MazenMawhoub/Assignment2.git
cd Assignment2
```

## Usage

Compile all programs:

```bash
make
```

Compile and run all programs (including `ldd simple_program`):

```bash
make run
```

Remove compiled executables and `.o` files:

```bash
make clean
```

## Repository Structure

```text
.
├── LICENSE
├── Makefile
├── README.md
├── answers.txt
├── file1.c
├── file2.c
├── process_creation.c
└── simple_program.c
```



## AUTHOR

- **Mazen Ahmed**



