# 🎖️ COMMANDO: Cinco Frentes

> Creado por **Ricardo Edreira**

Juego run-and-gun retro estilo *Commando 2*, hecho **100% con JavaScript vanilla y Canvas** en un solo archivo HTML. Sin librerías, sin dependencias, sin assets externos: gráficos pixel art procedurales y sonido sintetizado con Web Audio API.

**▶️ [Jugar ahora](https://RicardoEdreiraPenas.github.io/operacion-commando/)**

![HTML5](https://img.shields.io/badge/HTML5-Canvas-orange) ![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow) ![Size](https://img.shields.io/badge/peso-~60KB-green)

![Portada del juego](captura-portada.png)

## Capturas

| Asalto a la Ciudad | Jeep en el Ártico |
|---|---|
| ![Acción en la ciudad](captura-accion.png) | ![Conduciendo el jeep](captura-jeep.png) |

Controles táctiles en móvil:

![Controles en móvil](captura-movil.png)

## Características

- **5 mundos** con ambientación propia: jungla al anochecer, desierto, ártico con aurora boreal, ciudad en ruinas y base militar bajo la lluvia
- **Apuntado 360° con ratón** y movimiento independiente (correr y disparar en direcciones distintas)
- **Jefe final en cada mundo**: helicópteros con fases de ataque y un dron nodriza que lanza enjambres
- **7 tipos de enemigos**: fusileros, corredores, nidos de ametralladora, jeeps, tanques con obuses balísticos, drones y francotiradores con láser de aviso
- **Vehículo conducible**: jeep con metralleta montada, blindaje propio y atropellos
- **Airdrops** con armas mejoradas (ametralladora, escopeta, lanzacohetes) que caen por delante del jugador según su velocidad
- **Sistema de cobertura**: las balas chocan contra cajas y coches destruidos
- **3 niveles de dificultad** (Recluta / Soldado / Veterano) con scoring multiplicado
- **Soporte móvil**: controles táctiles con joystick de movimiento, stick de apuntado/disparo y botones en pantalla
- **Música de fondo** chiptune sintetizada, distinta en cada mundo, con botón de silencio
- Parallax multicapa estable, clima dinámico (nieve, lluvia, arena, brasas), explosiones con partículas y humo

## Controles

### Teclado y ratón

| Acción | Tecla |
|---|---|
| Apuntar / disparar | Ratón |
| Mover | A D o ← → |
| Saltar | Espacio / W |
| Agacharse (cobertura) | S / ↓ |
| Granada | K / C |
| Subir / bajar del jeep | E |

### Móvil (táctil)

Gira el teléfono en horizontal. Joystick izquierdo para moverte (empújalo hacia arriba para saltar), stick derecho para apuntar y disparar, y botones en pantalla para granada, jeep y silenciar la música.

## Ejecutar en local

Descarga `index.html` y ábrelo en cualquier navegador. Eso es todo.

## Detalles técnicos

- Resolución interna 480×270 escalada con `image-rendering: pixelated`
- Bucle de juego con *fixed timestep* (60 UPS) desacoplado del render
- Decoración del escenario anclada a coordenadas de mundo mediante hashing determinista (sin pop-in ni "nado" del parallax)
- Efectos de sonido generados proceduralmente (osciladores + buffers de ruido)
- Balística real en los obuses de tanque y granadas (gravedad + colisión)

## Licencia

Distribuido bajo licencia [MIT](LICENSE). Libre para usar, modificar y compartir.

---
Proyecto de portafolio de **Ricardo Edreira**. ¡PRs y sugerencias bienvenidas!
