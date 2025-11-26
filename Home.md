# Integración Simpson 1/3


# 📘 **Análisis de la Función `integracion`**

---

## 🔢 **Código de la Función**

```scala
def integracion(f: Double => Double, a: Double, b: Double): Double = {
  val xBarra = (a + b) / 2.0
  (b - a) * (f(a) + 4 * f(xBarra) + f(b)) / 6.0
}
```scala

# Características de la Función

## 1. Es una Función de Orden Superior (Higher Order Function)

**¿Qué significa?**  
Una función de orden superior es aquella que:

- Recibe una o más funciones como parámetros, **o**
- Devuelve una función como resultado

**En nuestro caso:**  
La función `integracion` recibe `f` como parámetro, donde `f` es una función.  
Esto convierte a `integracion` en una **función de orden superior**.

---

## 2. Es una Función con Nombre

- **Nombre:** `integracion`
- Se declara con la palabra clave `def`
- Puede ser reutilizada en cualquier parte del código
- Es parte del paradigma de **programación funcional declarativa**

## 3. Parámetros que Recibe

La función recibe 3 parámetros:

| Parámetro | Tipo | Descripción | Ejemplo |
|---|---:|---|---|
| `f` | `Double => Double` | Función a integrar | `f = (x: Double) => x * x` |
| `a` | `Double` | Límite inferior de integración | `a = 3.0` |
| `b` | `Double` | Límite superior de integración | `b = 5.0` |

### Detalle del parámetro `f`:

- **Tipo:** `Double => Double`  
- **Significado:** Es una función que toma un `Double` como entrada y devuelve un `Double`.  
- **Ejemplo:** `f = (x: Double) => x * x` representa la función \(f(x) = x^2\).

---

## 4. Tipo de Dato que Devuelve

- **Tipo de retorno:** `Double`  
- **Significado:** El resultado de la aproximación de la integral (valor numérico).  
- **Ejemplo:** Si calculamos \(\int_{3}^{5} (-x^{2} + 8x - 12)\,dx\), devuelve `7.333333...`.

---

## Funcionamiento Paso a Paso

Vamos a analizar cómo funciona la función con un ejemplo.
