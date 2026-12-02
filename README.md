# Documenting C++ with Doxygen

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Doxygen](https://img.shields.io/badge/docs-Doxygen-2C4AA8?style=flat-square)
![Make](https://img.shields.io/badge/build-Make-427819?style=flat-square&logo=gnu&logoColor=white)

C++ exercises written to practise **Doxygen documentation** and modular code: each program separates its logic into headers (`operation*.h`, `output.h`) and a `main` driver, with comments ready to generate a reference manual.

## Build & generate docs

```bash
cd Ejercicio1
make
doxygen Doxyfile
```

## Contents

- `Ejercicio1`: documented example program with Makefile and Doxyfile
- `practicas/10/Ejercicios/Ejercicio2-5`: modular programs (e.g. random vectors with `<random>`) split into operation and output headers
- `practicas/10/Ejercicios/ejerciciosclase`: in-class exercises

## Context

Lab assignment for *Informática Básica* (2024-25), B.Sc. Computer Engineering, Universidad de La Laguna.
