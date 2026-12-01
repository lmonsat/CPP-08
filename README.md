# C++ Module 08

Templated containers, iterators, and algorithms in **C++98** (42 Common Core).  
This module covers the Standard Template Library (STL), focusing on containers, iterators, and generic algorithms.

All exercises compile with `c++` using `-std=c++98 -Wall -Wextra -Werror`.

---

## Project Structure

```text
CPP-08/
├── en.subject.pdf
├── ex00/
│   ├── Makefile
│   ├── easyfind.hpp
│   └── main.cpp
├── ex01/
│   ├── Makefile
│   ├── Span.cpp
│   ├── Span.hpp
│   └── main.cpp
└── ex02/
    ├── Makefile
    ├── MutantStack.hpp
    └── main.cpp
```

---

## Exercises

### ex00: Easy find

Implements a function template `easyfind(const T &container, int n)` in `easyfind.hpp` that searches for the first occurrence of an integer in a container using `typename T::const_iterator`, returning `true` if found and `false` otherwise.

`main.cpp` tests `easyfind` with `std::vector<int>`, `std::list<int>`, `std::deque<int>`, and a `const std::vector<int>`.

**Build & Run:**
```bash
cd ex00
make
./easyfind
```

---

### ex01: Span

Implements the `Span` class (in Orthodox Canonical Form) to store up to `N` integers using `std::multiset<int>`.

Implemented members:
- `addNumber(int element)`: adds a single integer and throws `Span::MaxReachedException` when the capacity `_N` is already reached.
- `addNumbers(T first, T last)`: function template that inserts a range of integers using iterators (`std::distance`), throwing `Span::MaxReachedException` if adding the range would exceed `_N`.
- `shortestSpan()` / `longestSpan()`: return the smallest and largest distance (`unsigned int`) between stored numbers, or throw `Span::MoreValuesNeeded` if fewer than 2 numbers are stored.

`main.cpp` tests positive, negative, mixed, and identical values, exception handling (overflow and insufficient values), `addNumbers()` with `std::vector<int>`, and a `Span` populated with 10,000 numbers.

**Build & Run:**
```bash
cd ex01
make
./Span
```

---

### ex02: Mutated abomination

Implements the `MutantStack` class template (`template <typename T, typename Container = std::deque<T> >`) inheriting from `std::stack<T, Container>` (in Orthodox Canonical Form) to make it iterable.

It exposes `iterator`, `const_iterator`, `reverse_iterator`, and `const_reverse_iterator` from `container_type`, along with `begin()`, `end()`, `rbegin()`, and `rend()` (including `const` overloads) forwarding to the underlying container `c`.

`main.cpp` tests `push`, `top`, `pop`, `size`, forward and reverse iteration, `const_iterator` traversal on a `const MutantStack<int>`, and copying into a `std::stack<int>`.

**Build & Run:**
```bash
cd ex02
make
./Mutated
```

---

## Makefile Targets

All exercises (`ex00`, `ex01`, and `ex02`) provide standard Makefile rules:
- `make` / `make all`: builds the executable
- `make clean`: removes object files
- `make fclean`: removes object files and the executable
- `make re`: rebuilds from scratch

## Author
Lilian Monsat

[LinkedIn](https://www.linkedin.com/in/lilian-monsat)

## 42 School

This project was developed as part of the school's curriculum (https://42luxembourg.lu/).
