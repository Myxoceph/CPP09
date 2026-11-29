# CPP Module 09: STL

Part of the **42 C++ modules**: every exercise is written in **C++98** and compiled with `-Wall -Wextra -Werror -std=c++98`.

Three small programs, each built around a different standard container.

## Exercises

| Exercise | Program | What it does |
|---|---|---|
| `ex00` | `btc` | Reads a price database (`data.csv`) into a `std::map` and prints the value of a Bitcoin amount on each date of an input file, using the closest earlier date and validating dates and values. |
| `ex01` | `RPN` | Evaluates an expression in Reverse Polish Notation with a `std::stack`. |
| `ex02` | `PmergeMe` | Sorts a sequence of positive integers with the **Ford–Johnson merge-insertion** algorithm (Jacobsthal insertion order), once with `std::vector` and once with `std::deque`, and prints the time each took. |

## Build and run

Each exercise has its own `Makefile`:

```bash
cd ex00 && make && ./btc input.txt && cd ..
cd ex01 && make && ./RPN "8 9 * 9 - 9 - 9 - 4 - 1 +" && cd ..
cd ex02 && make && ./PmergeMe 3 5 9 7 4 && cd ..
```

`btc` expects the exchange-rate database provided with the subject as `data.csv` in the working directory; it is not included in this repository.

`make clean`, `make fclean` and `make re` are available in every exercise.
