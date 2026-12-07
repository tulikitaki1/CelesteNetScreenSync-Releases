# CelesteNetScreenSync

Mod independiente para **Celeste (Everest + CelesteNet)** diseñado para jugar con amigos sincronizando mecánicas, entidades y salas completas, con modo **Solo Visual** seguro por defecto y un completo **Modo Espectador**.

## Novedades recientes

### v1.12.0
- **Nuevo indicador de espectadores e iconos superiores**:
  - Quien te espectea ahora se muestra arriba con un **icono de ojo blanco** inline con los contadores: **1 espectador** = solo el icono de ojo; **2+ espectadores** = icono de ojo blanco con el número pequeño al lado.
  - Nueva opción para **ocultar el contador rojo** de amigos conectados (`Mostrar contador de amigos`).
  - Los contadores ganan nitidez automáticamente al abrir la lista `TAB`.
- **Colores de versión en TAB y HUD**:
  - **Azul**: jugadores con el mod en la última versión.
  - **Amarillo (warning)**: tú o cualquier usuario con versión desactualizada respecto a un compañero o a GitHub.
  - **Verde**: los clientes desactualizados ven en verde en la lista `TAB` a quienes ya juegan en una versión más actual.
- **Colores personalizados para amigos añadidos**:
  - Cambia el color local de cada amigo en `TAB` desde *Mod Options -> Modo Espectador -> Color de amigos* o con `/amc <jugador> <color>` (ej. `Morado`, `Cian`, `#FF6EC7`, `Defecto`).
  - Por defecto, los demás siguen viendo a ese amigo en rojo salvo que activen la nueva opción *Ver colores de amigos* (desactivada por defecto).
- **HUD de Espectador ampliado y tecla dedicada**:
  - Nueva tecla configurable en *Mod Options* para abrir/cerrar el HUD de espectador (sin asignar por defecto).
  - Nueva pestaña/franja **Viendo**: muestra en vivo a quién está especteando cada usuario con el mod (ej. `Sol -> Lulu14`) y te permite espectear al mismo jugador con **1 clic**.
  - Al abrir el HUD también ves la lista con los nombres de quienes te están especteando.
- **Actualizaciones siempre activas desde GitHub**:
  - Se eliminó el interruptor On/Off para que todos mantengan el mod actualizado durante el desarrollo.
  - Botón de 1 clic *Buscar y actualizar mod* al final de *Mod Options* y auto-actualización automática en el siguiente inicio si no se actualiza manualmente.

### v1.11.0
- Modo **Solo Visual** activado por defecto (todas las entidades de otros jugadores son puramente visuales y no interfieren con tu partida) + opción acoplada para activar salas sincronizadas interactivas.
- Fantasmas visuales de alta fidelidad con arte real de Celeste (medusas, peces globo, bloques Kevin, bloques móviles, nubes, fresas, jefes, Badelines y más) y corrección del bug al soltar medusas o en peces globo.
- Actualizador integrado desde GitHub desde *Mod Options*.

## Controles y comandos de chat

Todos los comandos locales son silenciosos (no se envían al chat público) y soportan autocompletado con `TAB` / flechas:
- `/sp <jugador>` o `/spec <jugador>`: espectea al jugador indicado sin añadirlo a amigos.
- `/am <jugador>`, `/amigo <jugador>`, `/fr <jugador>`: añade a amigos y lo comparte con quienes tienen el mod.
- `/amd <jugador>`, `/amigod <jugador>`, `/frd <jugador>`: elimina a un amigo de tu lista (`*` para vaciar).
- `/amc <jugador> <color|#RRGGBB>`: cambia el color de ese amigo en tu lista `TAB`.

Por defecto en partida:
- `.` (*Punto*): entrar / siguiente jugador en Modo Espectador.
- `0` o `Numpad 0`: salir de Modo Espectador.
- `*` (*Multiplicar Numpad*): reiniciar sala sincronizada.
