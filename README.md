# Key Sequence Detection (Easter Egg)

Este es un proyecto divertido de JavaScript que implementa un detector de secuencias de teclas. El objetivo es escuchar lo que el usuario escribe y, si la secuencia coincide con un "código secreto", se desbloquea contenido oculto en la pantalla (un *Easter Egg*).

Este reto está inspirado en el desafío "Key Sequence Detection" del curso JavaScript30 y videos de retos de JS.

## Demo
¡Puedes probar el proyecto aquí!
https://edusalazar0.github.io/Reto-B-sico-JS/

## Cómo usarlo
1. Abre la página web.
2. No verás ningún campo de texto, simplemente empieza a escribir en tu teclado.
3. **Pista:** El código secreto es una frase muy común al programar: `holamundo`.
4. Si escribes la secuencia correcta, ¡aparecerá una imagen sorpresa!

## Tecnologías utilizadas
* **HTML5:** Estructura semántica.
* **CSS3:** Estilos para la presentación y manejo de visibilidad (`display: none` vs `block`).
* **JavaScript (ES6+):**
    * Manejo de eventos (`keyup`).
    * Manipulación de Arrays (`push`, `splice`, `join`, `includes`).

## Explicación del Código
La lógica principal reside en un *Event Listener* que captura cada tecla presionada:

```javascript
window.addEventListener('keyup', (e) => {
    // 1. Agrega la tecla al array
    pressed.push(e.key);
    
    // 2. Mantiene el array del tamaño exacto del código secreto
    // eliminando las primeras letras si se excede el tamaño.
    pressed.splice(-secretCode.length - 1, pressed.length - secretCode.length);

    // 3. Verifica si la secuencia coincide
    if (pressed.join('').includes(secretCode)) {
        // Muestra el Easter Egg
    }
});
