# INCERPAZ: La Gran Obra — documento del juego y de los procesos de datos

Resumen del juego «La Gran Obra» y de los procesos de datos públicos (INE y Gaceta de SEPREC) del repositorio `hugop1006-cpu/incerpaz-la-gran-obra`, tal como están en la rama `main`.
Fecha de este documento: 9-12-2026. El sitio web nuevo (`site/`, `site-src/`, `server/`) vive en el mismo repositorio y se documenta en `PROYECTO-INCERPAZ.md`. Las reglas de trabajo están en `AGENTS.md` y el estado vivo en `.ia/ESTADO.md`.

## 1. En una página

| | |
|---|---|
| **Qué es** | Juego de plataformas 2D para navegador de la marca **INCERPAZ** (cerámica y materiales de construcción, Bolivia), con un minijuego tipo Tetris, más dos procesos automáticos de datos públicos (INE y Gaceta de SEPREC). |
| **Tecnología** | HTML + CSS + JavaScript puro con Canvas. Sin frameworks, sin build, sin imágenes ni sonidos externos: el arte se dibuja por código y el sonido se sintetiza con Web Audio. Los procesos de datos son Python. |
| **Dónde se juega** | Dentro del sitio nuevo, en `juego/index.html` (el generador del sitio copia el juego a `site/juego/`). El `README.md` explica cómo publicarlo además en GitHub Pages; https://hugop1006-cpu.github.io/incerpaz-la-gran-obra/ no se pudo comprobar al escribir este documento. |
| **Ramas** | El código vivo está en `main`. La rama por defecto de GitHub sigue siendo `claude/gracious-wright-mkglyk`, que quedó atrás (20-11-2026): al abrir un PR hay que elegir `main` como destino. |
| **Historia** | Una familia necesita su casa terminada antes de la tormenta. **Ladri**, un ladrillo con casco amarillo y botas, recorre la obra juntando materiales. |
| **Idioma** | Todo el texto del juego y de la documentación está en español. |
| **Licencia de arte** | 100 % original: ni personajes, ni sprites, ni sonidos de otros juegos. |

## 2. Estructura del repositorio (lo que toca al juego y a los datos)

```
index.html            página del juego (canvas + botones táctiles)
style.css             diseño responsive (horizontal, vertical, botones táctiles)
manifest.json         datos para instalarlo en el celular (pantalla completa, ícono)
icons/                íconos de la app (192 y 512 px, isotipo de INCERPAZ)
config.js             COLORES DE MARCA, logo, reglas, física y paletas por nivel
levels.js             los 5 niveles (mapas de texto editables)
js/font.js            fuente de píxeles 5x7 propia (con tildes, ñ, ¡ ¿ y flechas)
js/audio.js           efectos y música (Web Audio API, todo sintetizado)
js/sprites.js         arte dibujado por código: Ladri, enemigos, tiles, fondos, casa
js/game.js            motor del juego: física, colisiones, enemigos, jefe, menús, vista móvil
js/tetris.js          minijuego «Torre de Ladrillos»
tools/                pruebas: probar-niveles.js, probar-tetris.js y bot-lib.js (juego);
                      el resto (probar-sitio, comercio, admin…) son del sitio
ine-mensual/          descarga mensual de tablas del INE → CSV (Python)
gaceta-anual/         memorias anuales del rubro en la Gaceta de SEPREC → CSV (Python)
.github/workflows/    ine-mensual.yml y gaceta-anual.yml (programación automática)
docs/PROYECTO.md      este documento
```

Del sitio, solo para ubicarse: `site-src/` (generador y datos), `site/` (páginas generadas, incluida la copia del juego en `site/juego/`), `server/` (API), `wireframes/`, `Dockerfile`, `docker-compose.yml`, `Caddyfile` y `render.yaml` (despliegue preparado, no ejecutado). Las reglas y la memoria del trabajo: `AGENTS.md` (`CLAUDE.md` apunta a él), `PROYECTO-INCERPAZ.md` y la carpeta `.ia/` (`ESTADO.md`, `TAREAS.md`, `DECISIONES.md`, `COMUNICACION.md`, `traspasos/`).

## 3. El juego de plataformas

### 3.1 Cómo se juega

| Acción | Teclado | Celular |
|---|---|---|
| Moverse | ← → o A D | ◀ ▶ |
| Saltar (mantén para saltar más alto) | Espacio, ↑ o W | SALTO |
| Apilar un ladrillo bajo los pies | ↓, S o X | APILAR |
| Muro instantáneo | C o Shift | MURO |
| Pausa | P o Esc | botón II |
| Sonido | M | menú |

- **Vidas, puntaje, temporizador y puntos de control** a mitad de nivel. Se empieza con 3 vidas; cada 50 ladrillitos suma una vida extra.
- **Pisar** enemigos los vence (100 puntos). La carretilla los embiste sin pisarlos.
- **Apilar:** Ladri pone un ladrillo bajo sus pies para llegar a lugares altos. Hay un límite por nivel que se ve en el HUD («APILAR»). Una pared de 4 tiles necesita 1 ladrillo; de 5, 2.
- **Coleccionables:** ladrillitos (10 puntos) y **3 tejas doradas escondidas** por nivel (500 puntos cada una).
- **Power-ups:** casco reforzado (aguanta un golpe), carretilla (más velocidad y embiste durante 8 s), muro instantáneo (plataforma temporal de 3 tiles durante 7 s) y bolsa de ladrillos (+3 para apilar).
- **Enemigos:** termitas (patrullan), goteras (caen del techo cuando pasas debajo), humedad (nube que crece lentamente) y, en el último nivel, el jefe.
- **Final:** al vencer al jefe, la tormenta se aleja, Ladri llega a su casa terminada (con el logo en la fachada) y la familia lo recibe con fuegos artificiales; luego se muestra el puntaje.
- **Guardado:** niveles desbloqueados, récord, tejas y mejores puntajes en `localStorage` del navegador.

### 3.2 Los 5 niveles

| # | Etapa | Largo | Tiempo | Ladrillos | Monedas | Qué trae |
|---|---|---|---|---|---|---|
| 1 | **Cimientos** | 140 tiles | 240 s | 4 | 63 | Tutorial suave: zanjas, arena que frena, pared que obliga a apilar, 7 termitas. |
| 2 | **Muros** | 178 | 280 | 5 | 97 | Andamios, 3 plataformas móviles de grúa (2 horizontales y un ascensor), varillas filosas, 4 goteras. |
| 3 | **Losa y techo** | 176 | 300 | 5 | 76 | Tejados inclinados que resbalan (pendientes de 45°), tejas flotantes sobre el vacío, humedad. |
| 4 | **Acabados** | 170 | 300 | 6 | 74 | Interior con pisos brillantes (resbalan un poco), revestimientos cerámicos, 4 nubes de humedad. |
| 5 | **La Tormenta** | 180 | 300 | 6 | 69 | **Cámara forzada:** la lluvia avanza detrás y empuja a Ladri. Al final, el jefe **La Grieta**. |

Cada nivel tiene su paleta (`CONFIG.THEMES`), su música y su fondo. Los carteles de ayuda tienen una versión táctil para el celular.

### 3.3 El jefe: La Grieta

Parte el suelo de la arena abriendo grietas (con aviso de 1,25 s) y deja caer rocas del techo. Ladri se para junto a una grieta abierta y pulsa **apilar** para **sellarla con un ladrillo**: cada sello le quita 1 de 6 vidas al jefe (+500 puntos). Si se acaban los ladrillos mientras hay grietas, el juego regala uno para que nunca quede bloqueado. Si Ladri muere durante la pelea, reaparece en la entrada de la arena con el suelo reparado y el jefe conserva su vida.

### 3.4 Puntaje

Ladrillito 10 · pisar enemigo 100 · poder 200 · teja dorada 500 · grieta sellada 500 · bono de nivel 1000 · bono de tiempo 10 por segundo restante.

## 4. Minijuego: Torre de Ladrillos (`js/tetris.js`)

Tetris con tema de obra, accesible desde el menú de etapas (botón **MINIJUEGO: TORRE** o tecla **T**).

- Piezas = materiales (viga, bloque, ladrillo, cemento, teja, tablón, losa). Rotación SRS con patadas, bolsa de 7, pieza fantasma, 3 siguientes, guardar pieza y bloqueo con retardo.
- **La casa se construye:** cada 8 líneas sube una etapa de la obra (el fondo cambia); a las 40 líneas la obra termina (+5000).
- **Demolición:** cada 8 líneas llega una pieza bomba que borra un área de 3×3.
- **Modos:** Clásico, Sprint 40, Escombros, **Misiones** (5 objetivos, uno por etapa) y **Versus** (2 jugadores en el mismo teclado, o contra la CPU en 3 niveles: fácil, normal y difícil).
- **T-spin**, **poderes cargables** (Freno, Cemento, Niveladora), **bloque macizo** que no se borra salvo con la Demolición, y **gestos táctiles** en el celular.
- Los controles y las reglas completas están en el `README.md` de la raíz.

## 5. Cómo está hecho el motor (`js/game.js` y compañía)

- **Resolución interna** 480×272 (30×17 tiles de 16 px), escalada a la pantalla sin suavizado (píxeles nítidos). En el celular vertical la vista pasa a 288 px de ancho y el alto se calcula según la pantalla (formato móvil, ver 5.3).
- **Física con delta time:** pasos de hasta 1/120 s. Colisiones por tiles (sólidos, tablones que se atraviesan desde abajo, pendientes de 45° que resbalan y plataformas móviles que cargan al jugador). Valores principales en `config.js`: gravedad 950, velocidad 92 px/s, salto 330 (≈ 3,5 tiles, más corto si se suelta el botón), tiempo de gracia al caer 0,10 s y salto anticipado 0,12 s.
- **Niveles como texto:** cada nivel es un arreglo de 17 cadenas (una por fila) en `levels.js`, más metadatos (tiempo, ladrillos, tema, música, carteles, grúas, y en el nivel 5 la cámara forzada y el jefe). Se editan a mano; la leyenda de símbolos está en el encabezado de `levels.js` y en el README.
- **Arte por código** (`js/sprites.js`): Ladri y los enemigos con pixel art en cadenas de texto o formas, tiles con variantes, fondos con paralaje por etapa, arco de meta, banderas con el **isotipo de INCERPAZ** (2×3 baldosas), la casa que crece por etapas y la escena final.
- **Fuente propia** (`js/font.js`): 5×7 con tildes, ñ, ¡ ¿ y flechas. En el celular los textos se amplían (1,5× en menús, 1,25× en la partida).
- **Sonido** (`js/audio.js`): efectos sintetizados y una melodía original por nivel, jefe, título y final, con secuenciador simple. `M` silencia y se recuerda.
- **Entrada:** teclado, botones táctiles con varios dedos a la vez y toques sobre el canvas para los menús.

### 5.1 Marca y colores (`config.js`)

`BRAND` guarda los colores (rojo `#a31621` y amarillo `#f0c928` tomados del logo real, más oscuros, claros, dorado, azul de acento); `LOGO` guarda el texto del cartel («INCERPAZ», «CERÁMICA INDUSTRIAL», «CALIDAD TOTAL») y sus colores; `THEMES` tiene la paleta de cada etapa. Cambiar el logo o los colores es editar ese archivo.

### 5.2 Rendimiento y compatibilidad

Pensado para 60 fps; se pausa solo al perder el foco o cambiar de pestaña. Probado en Chromium (Playwright) y por capturas del usuario en iPhone. No hay pruebas en una variedad de teléfonos reales.

### 5.3 Formato móvil

- **Vertical a pantalla completa:** el juego llena la pantalla; los botones (◀ ▶, SALTO, APILAR, MURO) están en una barra inferior solo durante la partida. Los menús, la pausa, «Nivel completado», «Fin del juego» y el final tienen diseños propios para vertical.
- **Horizontal:** los botones flotan sobre el juego.
- **Android (Chrome):** pide pantalla completa al primer toque. **iPhone (Safari):** no se puede desde una página web; hay que usar Compartir → «Añadir a pantalla de inicio» (la pantalla de título lo avisa). `manifest.json` y los íconos permiten instalarlo.
- Los archivos se piden con un número de versión (`?v=13` en `index.html`) para evitar la caché vieja del teléfono; hay que subirlo cuando se cambie un archivo.

## 6. Procesos de datos (independientes del juego)

### 6.1 `ine-mensual/`

Baja cada mes las tablas públicas del INE de Bolivia que usan los tableros (cemento, precios de materiales de construcción, permisos de construcción, importaciones, población y hogares), las lee y las agrega a una base histórica en CSV.

- **Cómo:** busca el enlace de cada tabla por su título, descarga, calcula la huella sha256 y solo vuelve a leer si cambió. Fusiona lo nuevo, anota las correcciones del INE en `revisiones.csv`, revisa la calidad y marca las fuentes atrasadas.
- **Datos:** `ine-mensual/datos/` (series, catálogo, revisiones, estado e informes), guardados en git. Cargados 20 archivos de series.
- **Fuentes:** `fuentes.json`. Algunas solo se archivan sin leerse.
- **Programación:** `.github/workflows/ine-mensual.yml`, **día 15 de cada mes, 08:17 hora de Bolivia**. Ejecuta pruebas, actualiza, guarda un commit con los datos y abre un aviso (issue) si hay datos nuevos, atrasos o errores.
- **Pruebas:** `python3 -I -m unittest discover -s ine-mensual/tests` (20 pruebas, sin internet).
- **No cubre:** IPC (inflación) ni el PIB trimestral de la construcción.

### 6.2 `gaceta-anual/`

Busca las memorias anuales que las empresas del rubro cerámico publican en la Gaceta Electrónica de Comercio del SEPREC, descarga las nuevas, lee sus estados financieros y guarda las cifras para comparar a Incerco con otras empresas (márgenes, gastos, liquidez, endeudamiento).

- **Empresas seguidas (8):** `rg`, `gl`, `ib`, `es`, `pa`, `tj`, `mg`, `sb` (`empresas.json`: cada una con matrícula, tipo, mes de cierre y nota; además las ignoradas y las palabras de búsqueda para descubrir empresas nuevas).
- **Lectura de PDF:** texto digital o OCR (poppler + tesseract). El lector **desconfía de sí mismo**: un ejercicio queda `ok` solo si cumple igualdades contables, y toda lectura por OCR queda `revisar` hasta que una persona la confirme o la corrija (`corregir` y `confirmar`). Las cifras en `revisar` no se exportan.
- **Datos:** `gaceta-anual/datos/` (`memorias.csv` con 70 publicaciones, `cifras.csv`, estado e informes). `exportar` genera `pares.json` para la página «Directorio de finanzas» del tablero.
- **Programación:** `.github/workflows/gaceta-anual.yml`, **día 15 de junio a diciembre, 07:23 hora de Bolivia** (cada empresa publica en una fecha distinta; repetirlo es seguro).
- **Pruebas:** `python3 -I -m unittest discover -s gaceta-anual/tests` (41 pruebas, sin internet).
- **No cubre:** S.R.L. y unipersonales (no publican memoria), notas a los estados ni flujo de efectivo. Incerco mismo no figura.

Regla común: **no se toca `.github/workflows/` ni los datos de `*/datos/`** salvo que un encargo lo pida; los escriben los procesos automáticos. Nunca se ponen datos reales de Incerco, claves ni datos personales en el repositorio.

## 7. Pruebas y comprobaciones

| Qué | Comando | Qué hace |
|---|---|---|
| Niveles del juego | `node tools/probar-niveles.js [nivel…]` | Un robot juega cada nivel hasta la meta (y vence al jefe) y avisa si hay errores en consola. Necesita `npm i playwright`. |
| Minijuego | `node tools/probar-tetris.js` | Prueba automática de la Torre de Ladrillos. |
| INE | `python3 -I -m unittest discover -s ine-mensual/tests` | Sin internet. |
| Gaceta | `python3 -I -m unittest discover -s gaceta-anual/tests` | Sin internet. |
| A mano | abrir `index.html` | Debe cargar sin errores en la consola. |

Lo que el robot de niveles **sí** demuestra: los 5 niveles tienen un camino hasta la meta y el jefe se puede vencer sellando grietas, sin errores en consola, en vista horizontal y vertical. Lo que **no** demuestra: que las 15 tejas doradas se puedan recoger (se revisaron a mano contra el alcance de salto, no se probaron jugando), ni la comodidad en un teléfono real. El robot muere varias veces en algunos niveles y el nivel 2 le falla a veces por el ascensor de la grúa (es torpeza del robot, no un bloqueo del nivel).

## 8. Publicación

- **Juego dentro del sitio:** `node site-src/build.js` copia el juego de la raíz a `site/juego/` (sin indexar). Si se cambia un archivo del juego hay que regenerar el sitio y subir el número `?v=` de `index.html`.
- **GitHub Pages:** el `README.md` explica cómo publicarlo; su configuración actual no se pudo comprobar desde aquí.
- **Datos:** los flujos de GitHub Actions guardan commits propios («Datos del INE: AAAA-MM-DD», «Memorias del rubro: AAAA-MM-DD»). Las ejecuciones programadas corren en la **rama por defecto** (`claude/gracious-wright-mkglyk`), así que los datos del 15-11-2026 quedaron en esa rama y no en `main` (ver 11).
- **Sitio:** no se publica, no se despliega y no se corta incerpaz.com sin autorización explícita de Hugo.
- **Merge y deploy** los autoriza Hugo, por separado y por acción.

## 9. Cómo se trabaja (resumen de `AGENTS.md` y `.ia/COMUNICACION.md`)

- **Roles:** Hugo decide y autoriza cada tarea, cada merge y cada deploy. Claude diseña, escribe el ENCARGO y revisa el PR. Luna (Codex en la nube) implementa las tareas nuevas del sitio y abre el PR; Claude solo implementa si Hugo lo indica para una tarea concreta.
- **Canal:** GitHub como buzón. ENCARGO = issue con etiquetas `encargo` y `luna`; REPORTE = descripción del PR; Claude revisa en GitHub.
- **Reglas duras:** una rama propia por tarea (`claude/...` o `codex/...`), nunca en la rama principal; nada de merge ni deploy sin autorización; nunca claves, contraseñas, tokens ni datos personales en el repositorio; no inventar cifras ni datos de empresa; precios solo para cuentas verificadas y nunca en HTML estático; sin dependencias de npm ni frameworks; textos, documentación y commits en español.
- **Datos automáticos:** no se tocan `.github/workflows/` ni los datos de `*/datos/` salvo que un encargo lo pida.
- **Al terminar una tarea:** actualizar `.ia/ESTADO.md`, `.ia/TAREAS.md`, `.ia/DECISIONES.md` si hubo una decisión, y dejar un traspaso en `.ia/traspasos/` con la plantilla.

## 10. Historia resumida del repositorio

1. **Juego de plataformas** (desde el 20-10-2026): 5 niveles, jefe, power-ups, sonido, guardado, controles táctiles, final con escena y fuegos artificiales, logo y colores reales de INCERPAZ, formato móvil vertical a pantalla completa, textos ampliados, robot de pruebas.
2. **Minijuego Torre de Ladrillos:** modos Clásico, Sprint, Escombros, Misiones y Versus; poderes, T-spin, bloque macizo, gestos táctiles y CPU de 3 niveles.
3. **Datos del INE:** herramienta, pruebas, carga inicial (hasta septiembre de 2026) y flujo mensual (11-11-2026).
4. **Datos de la Gaceta:** herramienta, lector de estados financieros, carga inicial (12-11-2026) y flujo anual; luego se sumaron Margla y Soboce.
5. **Sitio web nuevo** (desde el 17-11-2026, en `main`): catálogo, cuentas con precios, comparador, buscador, PAVIC, tejas, panel de administración y de confianza; el juego enlazado desde el sitio. Detalle en `PROYECTO-INCERPAZ.md`.
6. **Forma de trabajo con Luna** (23 a 26-11-2026): ENCARGO y REPORTE por GitHub; PR #16 y #18 de Luna fusionados.

## 11. Estado y pendientes

- **Al 9-12-2026** (`.ia/ESTADO.md`): el juego no tiene tareas en curso. El trabajo activo es del sitio (issue #19 para Luna y datos que esperan a otras áreas).
- **Conocido, sin resolver:**
  - Los flujos programados corren en la rama por defecto vieja: los últimos datos (INE y Gaceta del 15-11-2026) no están en `main`, cuyo último dato del INE es del 11-11-2026. Hay que decidir si se cambia la rama por defecto a `main` o se traen esos commits.
  - Las tejas doradas no se verificaron con el robot (solo por revisión de diseño).
  - El robot de pruebas es flojo en la grúa del nivel 2; conviene mejorarlo antes de usarlo como prueba estricta (hoy no falla el juego, falla el robot).
  - No hay prueba en teléfonos reales más allá de las capturas del iPhone del dueño.
  - Si se cambia un archivo del juego, hay que subir el número `?v=` de `index.html` y regenerar el sitio.
