# ⚛️ DWEC: Demostración Interactiva de Métodos de Array en JavaScript

## 🎯 Descripción del Proyecto

Este proyecto es una herramienta educativa y de referencia desarrollada para el módulo profesional **Desarrollo Web en Entorno Cliente (DWEC)**. Su objetivo principal es demostrar de forma práctica e interactiva el funcionamiento de **39 métodos de `Array.prototype`** de JavaScript, abarcando los Resultados de Aprendizaje (RA) **RA3** (Manejo de estructuras de datos) y **RA4** (Uso de APIs del DOM para la interacción).

La aplicación presenta cada método con su descripción, un ejemplo de código, y un botón para ejecutar la función de demostración, mostrando el resultado en tiempo real.

## 🛠️ Tecnologías Utilizadas

* **JavaScript (ES6+):** Implementación de todos los métodos de array y la lógica de ejecución.
* **HTML5:** Estructura base de la página.
* **CSS3 (Bootstrap 5.3):** Estilos para una interfaz limpia, moderna y responsiva.

## 🚀 Instalación y Ejecución

Dado que este proyecto es una demostración en un único archivo HTML con JavaScript embebido, no requiere pasos de instalación complejos.

1.  **Clonar o Descargar:** Obtén el archivo `index.html` (o el código completo si es un repositorio).
2.  **Abrir en el Navegador:** Simplemente **abre el archivo `index.html`** directamente en tu navegador web preferido (Chrome, Firefox, Edge, etc.).
3.  **Interactuar:** Haz clic en el botón **"Ejecutar Ejemplo"** bajo cada método para ver su resultado.

## 📋 Métodos de Array Incluidos (Resumen por Categoría)

Se demuestra un total de 39 métodos, incluyendo los tradicionales y los más recientes que promueven la inmutabilidad (ECMAScript 2023).

| Categoría | Métodos Clave | Mutabilidad |
| :--- | :--- | :--- |
| **Acceso/Iteración** | `at()`, `entries()`, `keys()`, `values()`, `forEach()` | Inmutable |
| **Búsqueda/Prueba** | `every()`, `some()`, `includes()`, `indexOf()`, `lastIndexOf()`, `find()`, `findIndex()`, `findLast()`, `findLastIndex()` | Inmutable |
| **Transformación (Nuevo Array)** | `concat()`, `filter()`, `map()`, `flat()`, `flatMap()`, `slice()`, `toReversed()`, `toSorted()`, `toSpliced()`, `with()` | **Inmutable** |
| **Transformación (Modifica Original)** | `pop()`, `push()`, `shift()`, `unshift()`, `reverse()`, `sort()`, `splice()`, `copyWithin()`, `fill()` | **Mutable** |
| **Cadena/Reducción** | `join()`, `toString()`, `toLocaleString()`, `reduce()`, `reduceRight()` | Inmutable |

---

## 🔑 Puntos de Interés Educativo (RA3 & RA4)

### 1. Demostración de Métodos de Array (RA3)

Cada sección ilustra el uso correcto y el resultado esperado de los métodos de manipulación de arrays.

* **Inmutabilidad vs. Mutabilidad:** Se diferencia claramente en la descripción qué métodos modifican el array original (mutables: `push`, `pop`, `sort`, `splice`) y cuáles devuelven un nuevo array (inmutables: `map`, `filter`, `toSorted`, etc.).

### 2. Manipulación y Eventos del DOM (RA4)

El script de JavaScript implementa la lógica de la interfaz y la interacción:

* **Generación de Contenido (`RA4.2`):** La estructura completa de la lista de métodos (`<div class="method-section">`, `<h2>`, `<pre>`, etc.) se genera dinámicamente utilizando `document.createElement()` y `forEach()` sobre el array `examples`.
* **Manejo de Eventos (`RA4.3`):** El evento `onclick="showResult(index)"` en cada botón se utiliza para llamar a la función `showResult`, que ejecuta el código de demostración.
* **Modificación del DOM (`RA4.1`, `RA4.4`):** La función `showResult` manipula el DOM para:
    * Hacer visible el contenedor de resultados (`resultDiv.style.display = "block"`).
    * Insertar el resultado formateado mediante `resultDiv.textContent`.
* **Robustez:** Se utiliza un bloque `try...catch` en la función `showResult` para capturar y mostrar errores de ejecución, garantizando una experiencia de usuario robusta incluso si una demostración falla.

---

## 📝 Referencia de Métodos (Ejemplos destacados)

| Método | Concepto Clave | Estado del Array Original | Resultado del Ejemplo |
| :--- | :--- | :--- | :--- |
| **`at(-1)`** | Acceso con índice negativo. | Inmutable | `50` |
| **`copyWithin(0, 3)`** | Copia `[40, 50]` a la posición `0`. | **Mutable** | `[40, 50, 30, 40, 50]` |
| **`fill(0, 1, 3)`** | Rellena desde el índice 1 hasta (sin incluir) el 3. | **Mutable** | `[40, 0, 0, 40, 50]` |
| **`reduce((acc, n) => acc + n, 0)`** | Acumula la suma de todos los elementos. | Inmutable | `140` |
| **`toSorted()`** | Ordenación. Devuelve un **nuevo** array. | Inmutable | `[0, 40, 100, 200]` |
| **`splice(1, 2, 100, 200)`** | Elimina 2 elementos desde índice 1, inserta 100 y 200. | **Mutable** | `[40, 100, 200, 0]` |

## 👨‍🏫 Autor
* **Nombre del Autor:** Javier Parreño Garrido
* **Profesor:** Carlos Basulto Pardo
* **Módulo Profesional:** Desarrollo Web en Entorno Cliente (DWEC)
