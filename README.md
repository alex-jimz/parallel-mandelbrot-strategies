# Parallel Mandelbrot Strategies

This repository collects **three labs** from the **Parallelism course at FIB-UPC** around the same benchmark problem: computing the Mandelbrot set.

The common goal is to study how parallel design choices affect performance, scalability, and efficiency. The three parts build progressively from dependency analysis, to task-based OpenMP implementations, and finally to data-distribution and cache behavior.

## Project layout

- `par-lab3/`
  - Sequential experimentation with task-dependency structure using **Tareador** annotations.
  - Iterative and recursive variants:
    - `mandel-seq-iter-tar-original.c`
    - `mandel-seq-iter-tar-v2.c`
    - `mandel-seq-iter-tar-v3.c`
    - `mandel-seq-iter-tar-disable.c`
    - `mandel-seq-rec-tar-original.c`
    - `mandel-seq-rec-tar-leaf.c`
    - `mandel-seq-rec-tar-tree.c`
  - Focus: coarse vs finer task creation, estimated parallelism, and instrumentation overhead.

- `par-lab4/`
  - OpenMP task-based implementations and comparisons:
    - `mandel-omp-iter-v1.c`, `mandel-omp-iter-v2.c`
    - `mandel-omp-rec-v1.c`, `mandel-omp-rec-v2.c`
  - Focus: recursive vs iterative tiling, task granularity, synchronization cost, load balance, and scalability.

- `par-lab5/`
  - OpenMP implementations using different workload distributions:
    - `mandel-v1.c`
    - `mandel-v2.c`
    - `mandel-v3.c`
  - Focus: block/cyclic-like row decomposition, cache locality, and practical speedup for large matrices.

## Reports

- `par-lab3.pdf`
- `par-lab4.pdf`
- `par-lab5.pdf`

## Requirements

- GCC/Clang with OpenMP support (for labs 4 and 5).
- X11 development library (`-lX11`) if using display mode.
- Math library (`-lm`).
- Course helper environment for lab3 (Tareador + headers like `tareador.h`, plus optional visualization/trace headers used by local setup).

## Build (examples)

Adjust paths for your environment and headers.

```bash
# lab 3 (sequential + Tareador annotations)
gcc -O2 -I/path/to/tareador/include -L/path/to/tareador/lib \
    -ltareador -lX11 -lm par-lab3/mandel-seq-iter-tar-v3.c -o mandel-lab3

# lab 4 (OpenMP)
gcc -fopenmp -O2 -I/path/to/headers -lX11 -lm par-lab4/mandel-omp-rec-v2.c -o mandel-lab4-rec-v2

# lab 5 (OpenMP + larger default image params)
gcc -fopenmp -O2 -I/path/to/headers -lX11 -lm par-lab5/mandel-v3.c -o mandel-lab5-v3
```

## Run

All binaries follow a common CLI in these sources:

- `-d` render image on X display
- `-h` compute histogram
- `-o` write `mandel_image.jpg` and `mandel_histogram.out`
- `-i <maxiter>`
- `-c <x0> <y0>` (center point)
- `-s <size>`

Example:

```bash
./mandel-lab5-v3 -d -h -o -i 800 -c -0.5 0.0 -s 2.0
```

## What the labs compare

- **Lab 3**: models theoretical parallel potential by instrumenting different task structures in iterative and recursive formulations.
- **Lab 4**: compares iterative vs recursive OpenMP task decomposition; finer-grain/task decomposition generally improves balancing and speedup.
- **Lab 5**: studies memory and distribution effects, including cyclic/striped column-row assignment behavior and cache locality trade-offs.

The results highlight how parallelism depends on: task granularity, synchronization points, dependency structure, and memory access pattern.
