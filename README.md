# Ejercicios de Python - Fundamentos

Bienvenidos. Este repositorio contiene 9 ejercicios introductorios de Python. Cada archivo corresponde a un tema distinto. Debes completar el código en cada archivo siguiendo las instrucciones indicadas.

---

## Requisitos

- Python 3.x instalado
- Editor de texto o IDE (VS Code recomendado)

Para ejecutar cualquier ejercicio:

```
python ejeUno.py
```

---

## Ejercicio 1 — Variables ([ejeUno.py](ejeUno.py))

**Tema:** Declaración y uso de variables

**Instrucciones:**
1. Las variables `nombre`, `edad`, `altura` y `es_estudiante` ya están declaradas con valores de ejemplo.
2. Agrega una instrucción `print()` para mostrar el valor de **cada variable** en pantalla.
3. Asegúrate de que la salida indique claramente qué variable es cuál (por ejemplo: `"Nombre: Juan"`).

**Ejemplo de salida esperada:**
```
Nombre: Juan
Edad: 30
Altura: 1.75
Es estudiante: True
```

---

## Ejercicio 2 — Operadores ([ejeDos.py](ejeDos.py))

**Tema:** Operadores aritméticos

**Instrucciones:**
1. Las variables `a = 10` y `b = 5` ya están declaradas.
2. Realiza y muestra en pantalla las siguientes operaciones:
   - Suma (`a + b`)
   - Resta (`a - b`)
   - Multiplicación (`a * b`)
   - División (`a / b`)
   - División entera (`a // b`)
   - Módulo / residuo (`a % b`)
   - Potencia (`a ** b`)

**Ejemplo de salida esperada:**
```
Suma: 15
Resta: 5
Multiplicación: 50
División: 2.0
División entera: 2
Módulo: 0
Potencia: 100000
```

---

## Ejercicio 3 — Condicionales ([ejeTres.py](ejeTres.py))

**Tema:** Estructuras de control `if / elif / else`

**Instrucciones:**
1. Las variables `edad = 18` y `tiene_licencia = True` ya están declaradas.
2. Escribe una estructura condicional que evalúe:
   - Si la persona es **mayor de edad Y tiene licencia**: imprimir `"Puede conducir."`
   - Si es **mayor de edad pero NO tiene licencia**: imprimir `"Es mayor de edad pero no tiene licencia."`
   - Si es **menor de edad**: imprimir `"No puede conducir, es menor de edad."`
3. Prueba cambiando los valores de las variables para verificar los tres casos.

---

## Ejercicio 4 — Bucles ([ejeCuatro.py](ejeCuatro.py))

**Tema:** Estructuras de repetición `for` y `while`

**Instrucciones:**
1. La lista `numeros = [1, 2, 3, 4, 5]` ya está declarada.
2. Usa un bucle `for` para imprimir cada número de la lista.
3. **Bonus:** Usa un bucle `while` para hacer lo mismo (recorre la lista con un índice).

**Ejemplo de salida esperada:**
```
1
2
3
4
5
```

---

## Ejercicio 5 — Funciones ([ejeCinco.py](ejeCinco.py))

**Tema:** Definición y llamada de funciones

**Instrucciones:**
1. La función `saludar()` ya está declarada e imprime `"¡Hola, mundo!"`.
2. Crea una segunda función llamada `saludar_persona` que reciba un parámetro `nombre` e imprima `"¡Hola, [nombre]!"`.
3. Crea una tercera función llamada `sumar` que reciba dos números, los sume y **retorne** el resultado (no lo imprimas dentro de la función).
4. Llama a las tres funciones y muestra los resultados.

**Ejemplo de salida esperada:**
```
¡Hola, mundo!
¡Hola, Ana!
La suma es: 15
```

---

## Ejercicio 6 — Listas ([ejeSeis.py](ejeSeis.py))

**Tema:** Listas y sus métodos

**Instrucciones:**
1. La lista `frutas = ["manzana", "banana", "cereza"]` ya está declarada.
2. Realiza y muestra en pantalla las siguientes operaciones:
   - Imprimir la lista completa.
   - Acceder e imprimir el **primer** y el **último** elemento.
   - Agregar una nueva fruta con `.append()`.
   - Eliminar un elemento con `.remove()`.
   - Imprimir la longitud de la lista con `len()`.

---

## Ejercicio 7 — Diccionarios ([ejeSiete.py](ejeSiete.py))

**Tema:** Diccionarios y acceso a valores

**Instrucciones:**
1. El diccionario `persona` con claves `nombre`, `edad` y `altura` ya está declarado.
2. Realiza y muestra en pantalla las siguientes operaciones:
   - Imprimir el valor de cada clave individualmente.
   - Agregar una nueva clave `"ciudad"` con el valor `"Bogotá"`.
   - Actualizar el valor de `"edad"` a `31`.
   - Imprimir todas las claves del diccionario con `.keys()`.
   - Imprimir todos los valores con `.values()`.

---

## Ejercicio 8 — Tuplas ([ejeOcho.py](ejeOcho.py))

**Tema:** Tuplas e inmutabilidad

**Instrucciones:**
1. La tupla `colores = ("rojo", "verde", "azul")` ya está declarada.
2. Realiza y muestra en pantalla las siguientes operaciones:
   - Imprimir la tupla completa.
   - Acceder e imprimir el **segundo** elemento.
   - Imprimir la longitud de la tupla con `len()`.
   - Verificar si `"rojo"` está en la tupla usando `in` e imprimir el resultado.
3. Intenta modificar un elemento de la tupla y explica en un comentario por qué no es posible.

---

## Ejercicio 9 — Conjuntos ([ejeNueve.py](ejeNueve.py))

**Tema:** Conjuntos y operaciones entre ellos

**Instrucciones:**
1. Los conjuntos `conjunto1 = {1, 2, 3, 4, 5}` y `conjunto2 = {4, 5, 6, 7, 8}` ya están declarados.
2. Realiza y muestra en pantalla las siguientes operaciones:
   - **Unión** (`|` o `.union()`): todos los elementos de ambos conjuntos.
   - **Intersección** (`&` o `.intersection()`): elementos en común.
   - **Diferencia** (`-` o `.difference()`): elementos en `conjunto1` que no están en `conjunto2`.
   - **Diferencia simétrica** (`^` o `.symmetric_difference()`): elementos que no son comunes a ambos.

**Ejemplo de salida esperada:**
```
Unión: {1, 2, 3, 4, 5, 6, 7, 8}
Intersección: {4, 5}
Diferencia (C1 - C2): {1, 2, 3}
Diferencia simétrica: {1, 2, 3, 6, 7, 8}
```

---

## Criterios de evaluacion

| Criterio | Descripcion |
|---|---|
| Correctitud | El programa corre sin errores y produce la salida esperada |
| Completitud | Se cumplen todos los puntos de las instrucciones |
| Claridad | El codigo es legible y los `print()` muestran informacion clara |

---

*Cualquier duda, consulta durante clase o por correo.*
