El método de Simpson 1/3 es una técnica numérica para aproximar integrales definidas. Forma parte de las fórmulas de Newton–Cotes, desarrolladas entre los siglos XVII–XVIII para aproximar integrales usando polinomios.

---

# 🧑‍🔬 Breve Historia

El método lleva el nombre de Thomas Simpson (1710–1761), aunque versiones previas ya habían sido descritas por Isaac Newton.  
Simpson lo popularizó al mostrar que una integral puede aproximarse reemplazando la función con una parábola (polinomio de grado 2) que pasa por tres puntos:

- El inicio del intervalo: a
- El punto medio:  
  m = (a + b) / 2
- El final del intervalo: b

El método se llama “1/3” porque en la fórmula original aparece el factor:

(b - a) / 3

La regla clásica se escribía como:

h / 3 * [ f(x0) + 4 f(x1) + f(x2) ]

donde h = (b - a) / 2.

Si reemplazamos h:

h / 3  
= (b - a) / 2 / 3  
= (b - a) / 6

---

# ¿Para qué sirve?

Sirve para aproximar el valor del área bajo una curva entre dos puntos a y b cuando resolver la integral de forma exacta es difícil o imposible.

---

# 🌟 Idea Intuitiva

Simpson aproxima el área bajo la curva usando parábolas en lugar de líneas rectas.  
Esto mejora la precisión porque las parábolas se ajustan mejor a la forma de funciones curvas.

---

# 🧮 Paso a Paso del Método

## Paso 1: Identificar los límites
- a: límite inferior  
- b: límite superior  

## Paso 2: Calcular el punto medio
x̄ = (a + b) / 2

## Paso 3: Evaluar la función en tres puntos
- f(a): valor en el límite inferior  
- f(x̄): valor en el punto medio  
- f(b): valor en el límite superior  

## Paso 4: Aplicar la fórmula de Simpson 1/3
Integral aproximada = (b - a) * ( f(a) + 4 f(x̄) + f(b) ) / 6

---

# 📊 Ejemplo Numérico Completo

Calcular:

Integral entre 3 y 5 de la función:  
f(x) = -x² + 8x - 12

---

## Paso 1: Identificar límites
- a = 3  
- b = 5

## Paso 2: Calcular punto medio
x̄ = (3 + 5) / 2 = 4

## Paso 3: Evaluar la función

Función:  
f(x) = -x² + 8x - 12

Valores:

- f(3) = -(3)² + 8·3 - 12 = 3
- f(4) = -(4)² + 8·4 - 12 = 4
- f(5) = -(5)² + 8·5 - 12 = 3

## Paso 4: Aplicar la fórmula

I = (5 - 3) * ( 3 + 4·4 + 3 ) / 6

I = 2 * ( 3 + 16 + 3 ) / 6

I = 2 * 22 / 6

I = 44 / 6

I = 7.333...

---
