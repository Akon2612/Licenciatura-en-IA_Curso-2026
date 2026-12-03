# Introducción a los paradigmas

!!! info "Resumen"
    Un paradigma es una forma de pensar y estructurar programas: imperativo, funcional, orientado a objetos, lógico, etc.

## Ejemplo: factorial en distintos lenguajes

=== "Python"

    ```python
    def factorial(n):
        return 1 if n == 0 else n * factorial(n - 1)
    ```

=== "Haskell"

    ```haskell
    factorial :: Integer -> Integer
    factorial 0 = 1
    factorial n = n * factorial (n - 1)
    ```

## Ver también

- [Ejercicios de este tema](ejercicios.md)
