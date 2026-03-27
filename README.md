# OptimizacionFunciones | Karen Lorena Vergara Olayo | Optimización 2026-1

Colección de algoritmos de búsqueda de raíces y optimización implementados en Python.

# Advertencias, recomendaciones y limitaciones

## Bisección e Interpolación lineal:
- La función debe cambiar de signo en `[a, b]`. Si no hay cambio de signo, el método no puede determinar una raíz — puede que no exista, que haya más de una, o que la función toque el eje sin cruzarlo (ej. `x²`).
- En interpolación lineal, si `f(a) ≈ f(b)` (pendiente casi horizontal), el método falla por división por cero. Se recomienda ajustar el intervalo `[a, b]` para que los valores de la función en los extremos sean suficientemente distintos entre sí. 

## Newton-Raphson:
- Si la derivada se anula en algún punto durante la iteración, el método se detiene. Se recomienda mejorar el punto inicial `x0`.
- Si `x0` está fuera del dominio de la función (ej. logaritmo de negativo, raíz de negativo), el método falla. Se recomienda elegir un `x0` en una zona válida y continua.
- Puede diverger si `x0` está lejos de la raíz. El método lo detecta automáticamente tras 4 iteraciones con error creciente.
- Puede estancarse por límite de precisión de la máquina, especialmente con raíces de multiplicidad mayor a 1. Si necesita mayor precisión en raíces de multiplicidad mayor a 1, considere usar un método diferente como bisección.

## Razón dorada:
- Asume que la función tiene un único óptimo (unimodal) en el intervalo `[a, b]`. Si hay más de un mínimo o máximo en ese intervalo, el método puede converger a un valor incorrecto sin advertirlo.

## Método de Newton (optimización):
- Si la segunda derivada se anula durante la iteración (punto de inflexión), el método se detiene. Se recomienda mejorar el punto inicial `x0`.
- Puede converger a un mínimo cuando se buscaba un máximo, o al revés. Aún así, el resultado indica qué tipo de punto encontró realmente.
- Detecta divergencia automáticamente tras 4 iteraciones con error creciente.

## Interpolación cuadrática:
- Los tres puntos deben capturar la curvatura de la función. Si `f(x0)`, `f(x1)` y `f(x2)` están alineados, el método falla porque no puede construir una parábola.
- No tiene detección de divergencia. Si los puntos iniciales son inadecuados, puede iterar indefinidamente sin converger.

## Búsqueda aleatoria:
- Solo funciona para funciones de exactamente 2 variables.
- El resultado depende del azar. A más iteraciones, mejor resultado probable, pero no hay garantía de encontrar el óptimo.

# Sobre cómo escribir funciones y variables:

- La expresión ingresada para la función debe ser compatible con la sintaxis de `SymPy`.
- La expresión debe usar únicamente las variables declaradas. Si la expresión contiene una variable no definida en el campo de variables, el parser retorna `None`.
- Usa `*` para multiplicar, `**` para potencias, y funciones estándar: `sin`, `cos`, `exp`, `log`, `sqrt`.
- En búsqueda aleatoria, los límites se ingresan en el mismo orden que las variables: si las variables son `"x, y"`, entonces `lower_bounds` y `upper_bounds` corresponden a `[x_min, y_min]` y `[x_max, y_max]` respectivamente. Así mismo, las variables deben ingresarse como texto separado por comas, en el mismo orden en que aparecen en la expresión. Ej: `"x, y"`.
