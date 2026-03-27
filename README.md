# NEON INVADERS

Juego de tipo Space Shooter desarrollado en HTML5 puro, sin dependencias ni frameworks externos.

---

## Como ejecutar

1. Descargar o clonar el repositorio
2. Abrir el archivo `index.html` en el navegador (doble clic o arrastrar al navegador)
3. No se requiere servidor, instalacion adicional ni conexion a internet

Compatible con Chrome, Firefox, Edge y Safari en sus versiones actuales.

---

## Controles

| Tecla                  | Accion                     |
|------------------------|----------------------------|
| Flecha izq/der o A/D   | Mover nave horizontalmente |
| Flecha arr/abajo o W/S | Mover nave verticalmente   |
| Espacio o Z            | Disparar                   |
| P                      | Pausar / Reanudar          |

---

## Power-ups

| Tipo        | Efecto                                        |
|-------------|-----------------------------------------------|
| Rapid Fire  | Aumenta la cadencia de disparo                |
| Triple Shot | Dispara tres proyectiles simultaneos          |
| Shield      | Absorbe un impacto enemigo                    |
| Bomb        | Elimina todos los enemigos en pantalla        |

---

## Mecanicas

- 5 niveles con dificultad progresiva
- Jefe (boss) cada 3 niveles con barra de vida y disparo en rafaga
- Los enemigos incrementan velocidad conforme disminuye su numero
- Sistema de 3 vidas con periodo de invulnerabilidad tras recibir impacto
- Puntuacion maxima guardada localmente en el navegador

---

## Tecnologias utilizadas

- HTML5 Canvas API para el renderizado del juego
- Web Audio API para efectos de sonido generados por codigo
- CSS3 para animaciones y estilos visuales
- JavaScript vanilla para la logica completa del juego

---

## Estructura del proyecto

```
neon-invaders/
    index.html
    README.md
```

---

Desarrollado con Vibe Coding - 2025
