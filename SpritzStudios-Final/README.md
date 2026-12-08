# Spritz Studios – Proyecto Final

**Graphics for Videogames I · GAME 2101**
Universidad Interamericana de Puerto Rico, Recinto de Bayamón
Prof. Jonathan Martínez Vázquez

## El juego

Tobu, una pequeña mosca, tiene que cruzar un bosque nocturno junto a una charca esquivando a sus depredadores. En el camino, un caracol le da ánimo: "¡No te rindas, tú puedes!". Si llega a la meta, gana.

## Equipo

| Miembro | Rol |
|---|---|
| Neftalí Valentín Hernández | Organización del equipo (Trello, GitHub, presentación), bocetos y pixel art |
| Carlos R. Ocasio Valentín | Diseño, arte y sonidos |
| Henry Mercado Collazo | Programación en Unreal Engine 5 |

## Contribuciones de cada miembro

### Neftalí Valentín Hernández – Organización y arte
- Organizó el proyecto en Trello: una lista por miembro, con tareas, fechas y checklists
- Creó este repositorio y organizó los archivos del equipo
- Hizo la presentación del equipo y su presentación individual
- Dibujó bocetos a mano (dos versiones del caracol NPC) y los pasó a pixel art en **Pixelorama** como ideas antes de la versión final de Carlos
- Preparó el proyecto base en Unreal Engine 5

### Carlos R. Ocasio Valentín – Diseño, arte y sonido
- Todo el arte del juego en pixel art, hecho en **Aseprite** (archivos en `Art/Aseprite` y `Art/Sprites`)
- Tobu, la mosca protagonista, con sus animaciones
- Caracol NPC, árboles del fondo y botones de nenúfar del menú
- Paletas de color de cada personaje (`Art/Color_Palettes`)
- Logo de Spritz Studios y bocetos del juego (`Art/Exports`)
- Los 7 sonidos del juego (`Audio/`): voces del caracol, la abeja y la rana (NPC); siseos y golpe de la araña (enemigo)
- [Carlos: confirma o corrige esta lista]

### Henry Mercado Collazo – Programación
- Programación del juego en Unreal Engine 5 con Blueprints
- Movimiento de Tobu, enemigos, caracol NPC, POI y menú
- Se encarga de que el juego corra y de empaquetar el demo
- [Henry: confirma o corrige esta lista y sube aquí el proyecto de Unreal]

## Estructura del repositorio

| Carpeta | Contenido |
|---|---|
| `Art/Aseprite/` | Archivos de trabajo del arte (Tobu, caracol, árboles, botones) |
| `Art/Sprites/` | Sprites exportados del equipo |
| `Art/Sprites_UE5/` | Sprite sheets listos para importar en Unreal (ver `LEEME.txt`) |
| `Art/Color_Palettes/` | Paletas de color de Carlos (caracol, Tobu, árboles) y una vista previa en PNG |
| `Art/Exports/` | Logo y otros exports |
| `Art/Bocetos_Neftali/` | Bocetos a mano de Neftalí |
| `Audio/` | Sonidos del juego en .wav, hechos por Carlos |
| `Docs/Presentacion/` | Presentación del equipo |
| `Docs/Trello/` | Capturas del tablero de Trello |

## Cómo trabajamos

1. Cada tarea se crea y se asigna en Trello.
2. Cada miembro trabaja en su parte y la sube aquí con un commit que diga qué hizo.
3. El proyecto de Unreal Engine 5 se sube en su propia carpeta. El `.gitignore` ya excluye las carpetas temporales de Unreal.

## Herramientas

Unreal Engine 5.6 · Aseprite · Pixelorama · Trello · GitHub
