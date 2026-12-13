# SB-fights-
fight with sb characters

Juego 1v1 local (hot-seat) en un solo `index.html`, sin dependencias. Tablero de 16×16 convertido en un **archipiélago flotante estilo Slap Battles de Roblox**: cielo pastel con sol y nubes, cuatro islas temáticas (pradera, magma, hielo y algodón) con bordes en acantilado, puentes de madera sobre el vacío, portales brillantes y estrellas que parpadean. Las fichas son **bloques tipo LEGO/Roblox**: cabeza, torso, brazos y piernas dibujados con cuadrados y rectángulos en SVG, con anillo de color por jugador y barra de vida. El terreno es decorativo: no cambia las reglas.

## Cómo jugar

1. **Draft:** cada jugador arma un equipo de **5 personajes** mezclando `diamond`, `extended`, `kraken` y `tinkerer` a voluntad. Clic en una carta para añadir una copia; **Quitar una copia** o **Limpiar selección** para corregir.
2. **Batalla:** tablero de **16×16**. En tu turno seleccionas **uno** de tus personajes y puedes moverlo, atacar o usar sus habilidades. Con el personaje seleccionado, pulsa **E** para su primera habilidad y **R** para la segunda si llega a tener dos; también puedes usar los botones del panel.
3. **Ataque:** el daño depende del personaje. El alcance también:
   - `diamond`: **40** de daño a distancia **1** (casillas vecinas, incluye diagonales).
   - `extended`: **40** de daño, **solo a distancia exacta 3** en cualquier dirección (horizontal, vertical o diagonal). Las casillas a distancia 1 y 2 **no** son válidas.
   - `kraken`: **53** de daño a distancia **1**.
   - `tinkerer`: **54** de daño a distancia **1**.
4. **Knockback:** al golpear, el objetivo es empujado en dirección contraria al atacante: **4 casillas** con `diamond`, `kraken` y `tinkerer`, **1 casilla** con `extended`. El empuje se detiene en el borde o si hay otro personaje. Un objetivo invencible no recibe daño ni empuje.
5. **Barra de vida:** verde por encima del 50 %, amarilla entre 25 % y 50 %, roja por debajo del 25 %. El cursor sobre una ficha muestra sus PV exactos.
6. Gana quien deja al otro sin personajes.

Botones/atajos: **E · Invencibilidad** / **E · Salir de habilidad** (diamond), **E · Mano del Abismo** (kraken), **E · Frenzy Bot** (tinkerer), **R** reservado para una segunda habilidad, **Terminar turno**, **Revancha** (mismos personajes) y **Cambiar personajes** (nuevo draft).

## Personajes

| Personaje | Vida | Movimiento | Ataque | Knockback | Habilidad |
|---|---:|---|---:|---:|---|
| diamond | 100 | Reina, hasta 3 casillas | 40, a distancia 1 | 4 casillas | Invencible 1-2 turnos sin moverte, cada 2 turnos |
| extended | 100 | 1 casilla en cualquier dirección | 40, solo a distancia exacta 3 | 1 casilla | Ninguna |
| kraken | 120 | Reina, hasta 4 casillas | 53, a distancia 1 | 4 casillas | Mano del Abismo: tentáculo 3×2 al frente, cada 2 turnos |
| tinkerer | 100 | Reina, hasta 4 casillas | 54, a distancia 1 | 4 casillas | Frenzy Bot: 3 bots rectos hasta 4 casillas, cada 3 turnos |

**Habilidad de diamond:** al activarla queda invencible entre 1 y 2 turnos y no puede moverse (sí puede atacar). El botón «Salir de habilidad» aparece en su turno siguiente para terminar tras 1 turno; si no se pulsa, termina automáticamente al acabar el segundo turno. Desde que sale, espera 2 de sus turnos para volver a usarla.

**Habilidad de kraken — Mano del Abismo (`E`):** invoca un tentáculo en un área de **3×2 casillas** justo delante de kraken. El área se orienta según su última dirección de movimiento (al empezar, mira hacia el rival). Golpea con 53 de daño y 4 de knockback a los enemigos dentro de ese rectángulo, deja una marca turquesa en el suelo y termina el turno. Luego espera 2 turnos propios. No se puede usar si ya estás resolviendo un ataque.

**Habilidad de tinkerer — Frenzy Bot (`E`):** despliega **3 bots** en tres carriles paralelos delante de tinkerer, orientados según su última dirección de movimiento. Cada bot avanza en línea recta hasta **4 casillas** y explota al encontrarse con el primer enemigo de su carril, sin que los aliados lo bloqueen. Cada impacto hace **54** de daño y **4** de knockback. Deja marcas verdes en las casillas de impacto (o de lanzamiento si no hay objetivo) y termina el turno. Luego espera 3 turnos propios.

**Stats de kraken calculadas desde Slap Battles:** la wiki indica `power 53`, `speed 17` y `ability_cooldown 10 s` (5 s al aparecer). Daño = `53 × 1 = 53`. Movimiento = `floor(17 / 4) = 4` casillas. Cooldown = `floor(10 / 4) = 2` turnos propios. Vida = **120** (dato dado). El knockback de 4 casillas y el área 3×2 son una convención del tablero, no un dato de la wiki.

**Stats de tinkerer calculadas desde Slap Battles:** la wiki indica `power 54`, `speed 16` y `ability_cooldown 15 s` tras desplegar los 3 bots. Daño = `54 × 1 = 54`. Movimiento = `floor(16 / 4) = 4` casillas. Cooldown = `floor(15 / 4) = 3` turnos propios. Vida = **100** (valor por defecto del tablero). El knockback de 4, los 3 carriles y el alcance de 4 casillas de los bots son una convención del tablero.

## Abrir

Abre `index.html` en el navegador. No necesita servidor ni instalación.

## Publicar

El nombre del repositorio en GitHub es `SB-fights-`. El título del juego es `SB-fights-`.

```bash
git remote add origin git@github.com:OHIOOXN/SB-fights-.git
git push -u origin main
```

Luego publica la rama `main` en GitHub Pages desde Settings → Pages.
