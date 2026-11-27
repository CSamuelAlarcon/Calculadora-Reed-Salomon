# Calculadora Reed-Solomon

Herramienta didáctica para codificar y decodificar mensajes con códigos Reed-Solomon, paso a paso. Trabajo Final Integrado de Comunicación de Datos (UTN).

Está hecha en HTML, CSS y JavaScript puro, sin frameworks ni dependencias. Se ejecuta completa en el navegador, sin servidor.

**Versión publicada:** https://csamuelalarcon.github.io/Calculadora-Reed-Salomon/

## Qué hace

La calculadora recorre el ciclo completo de un código Reed-Solomon:

1. **Configuración.** Se elige el tamaño de símbolo `m` (de 3 a 8 bits), la cantidad de símbolos de mensaje `k` y la capacidad de corrección `t`. La calculadora deriva `n = k + 2t` y verifica que `n ≤ 2^m − 1`.
2. **Codificación.** Dado un mensaje de `k` símbolos, construye el polinomio generador `G(x)` y calcula el codeword `T(x)` con codificación sistemática: los primeros `k` símbolos son el mensaje original y los últimos `2t` son la paridad. También muestra la tabla de logaritmos del cuerpo GF(2^m).
3. **Canal.** Permite editar cualquier símbolo del codeword para simular errores de transmisión.
4. **Decodificación.** Calcula los síndromes, el polinomio localizador de errores Λ(x), las posiciones y magnitudes de los errores, y el codeword corregido. Si hay más errores que `t`, informa que el codeword no es corregible.

### Ejemplo del anteproyecto

El botón "Cargar ejemplo del anteproyecto" configura RS(7,3) sobre GF(16) con el mensaje `12, 6, 3`:

- Polinomio generador: `G(x) = x⁴ + 13x³ + 12x² + 8x + 7`
- Codeword: `12, 6, 3, 3, 12, 8, 0`

## Cómo usarla

- **En línea:** abrir el link de la versión publicada.
- **Local:** descargar el repositorio y abrir `index.html` en cualquier navegador. No requiere instalación ni servidor.

## Estructura del proyecto

```
index.html          Interfaz de la calculadora
css/style.css       Estilos (incluye modo oscuro automático)
js/gf.js            Aritmética del cuerpo de Galois GF(2^m)
js/poly.js          Operaciones con polinomios sobre GF(2^m)
js/rsEncoder.js     Polinomio generador y codificación
js/rsDecoder.js     Síndromes, localización y corrección de errores
js/app.js           Controlador de la interfaz
```

Los módulos se cargan en ese orden porque cada uno depende de los anteriores. Los módulos de lógica (`gf`, `poly`, `rsEncoder`, `rsDecoder`) no tocan el DOM, así que también pueden ejecutarse en Node.

## Cómo funciona

### Aritmética en GF(2^m)

Cada símbolo es un elemento de GF(2^m), representado como un entero de 0 a 2^m − 1. La suma y la resta son un XOR. La multiplicación y la división usan tablas de logaritmo y antilogaritmo, que se construyen una sola vez a partir de un polinomio primitivo.

| m | Polinomio primitivo |
|---|---------------------|
| 3 | x³ + x + 1 |
| 4 | x⁴ + x + 1 |
| 5 | x⁵ + x² + 1 |
| 6 | x⁶ + x + 1 |
| 7 | x⁷ + x³ + 1 |
| 8 | x⁸ + x⁴ + x³ + x² + 1 |

### Codificación

El generador se construye como `G(x) = (x + α¹)(x + α²)···(x + α^2t)`. El mensaje se multiplica por `x^2t` y se divide por `G(x)`. El resto de esa división es la paridad, que se agrega al final del mensaje.

### Decodificación

1. **Síndromes:** se evalúa el codeword recibido en `α¹ … α^2t`. Si todos dan cero, no hay errores detectables.
2. **Berlekamp-Massey:** a partir de los síndromes se obtiene el polinomio localizador Λ(x) y la cantidad de errores.
3. **Búsqueda de Chien:** se prueba cada posición del codeword para ver cuáles anulan a Λ(x). Esas son las posiciones con error.
4. **Forney:** se calcula la magnitud de cada error a partir del evaluador Ω(x) y de la derivada de Λ(x).
5. **Corrección y verificación:** se aplica un XOR en cada posición con error y se recalculan los síndromes del resultado para confirmar que la corrección es válida.

El anteproyecto resuelve el localizador a mano con el método de Peterson-Gorenstein-Zierler (PGZ). En el software se implementó Berlekamp-Massey, que da el mismo resultado para pocos errores pero no exige conocer de antemano cuántos errores hay ni resolver un sistema de ecuaciones distinto en cada caso.

### Convenciones del código

- Mensaje, codeword y `G(x)` se guardan con el coeficiente de mayor grado primero (`T(x) = [12, 6, 3, 3, 12, 8, 0]` es x⁶ … x⁰).
- Λ(x) y Ω(x) se guardan en orden ascendente (índice 0 = término independiente), que es la convención habitual de Berlekamp-Massey.
- La posición de un error se identifica por el exponente de x, como en el anteproyecto.

## Limitaciones

- Tamaño de símbolo `m` de 3 a 8 bits.
- Se procesa un único bloque por vez. No hay interleaving ni concatenación de bloques.
- Si los errores superan `t`, la decodificación falla de forma controlada y lo informa.

## Autoría

- **Autores:** Alarcón Cecilio Samuel, Borsella Valentina 3K4
- **Materia:** Comunicación de Datos, UTN FRT
