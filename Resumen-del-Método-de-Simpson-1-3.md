El método de Simpson 1/3 es una técnica numérica para aproximar integrales definidas. Forma parte de las **fórmulas de Newton–Cotes**, desarrolladas entre los siglos XVII–XVIII para aproximar integrales usando polinomios.

---

# 🧑‍🔬 Breve Historia

El método lleva el nombre de **Thomas Simpson (1710–1761)**, aunque versiones previas ya habían sido descritas por **Isaac Newton**.  
Simpson lo popularizó al mostrar que una integral puede aproximarse reemplazando la función con una **parábola** (polinomio de grado 2) que pasa por tres puntos:

- El inicio del intervalo: **a**
- El punto medio:  
  \[
  m = \frac{a + b}{2}
  \]
- El final del intervalo: **b**

El método se llama **1/3** porque en la fórmula original aparece el factor:

\[
\frac{b - a}{3}
\]

La regla clásica se escribía como:

\[
\frac{h}{3}\,[f(x_0) + 4f(x_1) + f(x_2)]
\]

donde \( h = \frac{b-a}{2} \).

Si reemplazamos \( h \):

\[
\frac{h}{3}
= \frac{(b-a)/2}{3}
= \frac{b-a}{6}
\]

---

# ¿Para qué sirve?

Sirve para aproximar integrales definidas del tipo:

\[
\int_a^b f(x)\,dx
\]

cuando resolver la integral analíticamente es difícil o imposible.

---

# 🌟 Idea Intuitiva

Simpson aproxima el área bajo la curva usando **parábolas** en lugar de líneas rectas.  
Esto mejora la precisión porque las parábolas se ajustan mejor a la forma de funciones curvas.

---

# 🧮 Paso a Paso del Método

## **Paso 1: Identificar los límites**
- \( a \): límite inferior  
- \( b \): límite superior  

## **Paso 2: Calcular el punto medio**
\[
\bar{x} = \frac{a + b}{2}
\]

## **Paso 3: Evaluar la función en tres puntos**
- \( f(a) \): valor en el límite inferior  
- \( f(\bar{x}) \): valor en el punto medio  
- \( f(b) \): valor en el límite superior  

## **Paso 4: Aplicar la fórmula de Simpson 1/3**
\[
\int_a^b f(x)\,dx \approx (b - a)\,\frac{f(a) + 4f(\bar{x}) + f(b)}{6}
\]

---

# 📊 Ejemplo Numérico Completo

Calcular:

\[
\int_3^5 (-x^2 + 8x - 12)\,dx
\]

## **Paso 1: Identificar límites**
- \( a = 3 \)  
- \( b = 5 \)

## **Paso 2: Calcular punto medio**
\[
\bar{x} = \frac{3 + 5}{2} = 4
\]

## **Paso 3: Evaluar la función**

Función:
\[
f(x) = -x^2 + 8x - 12
\]

Valores:

- \( f(3) = -(3)^2 + 8(3) - 12 = 3 \)
- \( f(4) = -(4)^2 + 8(4) - 12 = 4 \)
- \( f(5) = -(5)^2 + 8(5) - 12 = 3 \)

## **Paso 4: Aplicar la fórmula**

\[
I \approx (5 - 3)\,\frac{3 + 4(4) + 3}{6}
\]

\[
I \approx 2\,\frac{3 + 16 + 3}{6}
\]

\[
I \approx 2\,\frac{22}{6}
\]

\[
I \approx \frac{44}{6}
\]

\[
I \approx 7.333\ldots
\]

---
