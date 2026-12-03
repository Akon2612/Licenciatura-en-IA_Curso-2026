# Cómo escribir fórmulas y código

## Fórmulas (LaTeX)

En línea: `$x^2 + y^2 = r^2$` se ve así: $x^2 + y^2 = r^2$

En bloque:

```
$$
\int_0^1 x^2\,dx = \frac{1}{3}
$$
```

se ve así:

$$
\int_0^1 x^2\,dx = \frac{1}{3}
$$

## Código

````
```python
def suma(a, b):
    return a + b
```
````

## Código en varios lenguajes (pestañas)

````
=== "Python"

    ```python
    print("hola")
    ```

=== "Haskell"

    ```haskell
    main = putStrLn "hola"
    ```
````

## Cajas de aviso y soluciones plegables

```
!!! warning "Ojo"
    Esto cae en el examen.

??? success "Solución"
    Aquí va la solución.
```

## Lista de ejercicios

```
- [x] Ejercicio resuelto
- [ ] Ejercicio pendiente
```
