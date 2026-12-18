# 🌿 Mundo Natural — la vida de Bulbasaur

Juego de mundo abierto natural estilo Pokémon (fan game personal, sin publicar comercialmente):
naces en un entorno, sobrevives comiendo bayas, exploras 7 biomas conectados,
peleas con criaturas salvajes y subes de nivel, con narración estilo TikTok.

**Se juega en horizontal** 📱↔️ Si el móvil está en vertical, el juego avisa que lo gires
(se puede jugar así de todos modos con el botón del aviso).

## Cómo jugar
- Al abrir, elige dónde naces: 🌿 Selva, 🌲 Bosque, 🌸 Pradera, 🏖️ Playa,
  🌵 Desierto, ❄️ Nieve o 🌋 Volcán. Cada entorno tiene su historia, comida y peligro.
- **Teclado:** WASD/flechas mover · **X** atacar · **Q** o **1-4** cambiar ataque ⚔️ · **Espacio** saltar · **C** comer · **Z** dormir/despertar · **Enter** chat.
- **Móvil (horizontal):** joystick a la izquierda · botón **A** atacar · **⚔️** cambiar ataque · **B** comer · **S** saltar · **Z** dormir · botón 💬 chat.
- Barras: ❤️ vida (verde/amarilla/roja), 🍎 hambre (baja con el tiempo; si llega a 0 pierdes vida)
  y barra azul de experiencia. Come bayas 🫐 de los arbustos con B/C junto a ellos.
- Dormir recupera vida pero el hambre sigue bajando. Si te desmayas, despiertas donde naciste.
- Hay ciclo día/noche, minimapa con los biomas y nombre del entorno al entrar.

## Archivos
En GitHub el juego va en **varios archivos** por el límite de subida
(el archivo único de 15.4 MB rebotó con error 413 al subirlo); el juego
publicado en GitHub Pages funciona igual, con los 988 Pokémon:
- `index.html` — el código del juego y los datos ligeros (~0.87 MB).
- `datos_sprites_1.js` … `datos_sprites_5.js` — los sprites de los 988
  Pokémon partidos en 5 archivos de ~3.4 MB o menos, que el `index.html`
  carga en orden antes de arrancar. Deben ir **todos junto al
  `index.html`** en la raíz del repo; si falta alguno, el juego avisa
  con un letrero amable y sigue funcionando (esos Pokémon se ven como
  sombra). Cada hoja solo se decodifica cuando ese Pokémon aparece
  cerca. Para que quepa, quieto/caminar van a resolución completa y
  ataque/comer/herido/dormir a mitad de resolución con cuadros clave;
  83 especies populares van 100% originales.
- La versión de **un solo HTML** con todo embebido (~26 MB) sigue existiendo
  en local (`your_files/mundo_natural/index.html`); es la misma, solo
  que GitHub no la deja subir de una pieza.
- El código fuente editable está en `~/workspace/mundo_natural/`
  (`template.html` + `build.py`; versión GitHub: `build_github.py` +
  `dividir_github.py`).

## Añadir más personajes
Mándame el zip PMD del Pokémon (como el de Bulbasaur) y yo lo meto: se agrega una entrada
en el objeto `PERSONAJES` del código con sus hojas Idle/Walk/Attack/Hurt/Eat/Sleep
(8 direcciones) y queda elegible. Lo mismo para entornos nuevos: se agregan en `ENTORNOS`
y en la función `biomaEn`.

## Publicar gratis
**GitHub Pages:**
1. Crea un repositorio nuevo en github.com (p. ej. `mundo-natural`), público.
2. Sube `index.html`, `datos_sprites_1.js` … `datos_sprites_5.js`
   (y este `README.md`) a la rama `main`, todos en la raíz.
3. En el repo: **Settings → Pages**.
4. En "Build and deployment", Source: **Deploy from a branch**;
   Branch: **`main`** y carpeta **`/ (root)`** → **Save**.
5. Espera 1-2 minutos: tu juego queda en
   `https://tunombre.github.io/mundo-natural/`.

**itch.io (más fácil desde el móvil):** crea cuenta → "Upload new project" → tipo HTML →
sube un zip con `index.html` + `datos_sprites_1.js` … `datos_sprites_5.js`
(o el HTML único de ~26 MB) → marca "This file will be played in the browser".
Queda en `tunombre.itch.io/mundo-natural`.

Ojo: es un fan game con personajes de Pokémon; compártelo gratis y sin venderlo para no tener problemas.

## Siguientes pasos (de una cosa a la vez)
1. Más personajes jugables (mándame los sprites).
2. Evolución al subir de nivel (Bulbasaur → Ivysaur → Venusaur).
3. Clima: lluvia en la selva, tormenta de arena, nevada.
4. Cuevas y lugares secretos con comida especial.
5. Manada: que otros Pokémon te sigan y te ayuden.

## Mapa grande estilo Esmeralda (GBA)
- El mundo creció de 4200×3200 a **7200×5400** (casi el triple de área).
- Terreno por **tiles de 32px** dibujados por código, inspirado en GBA sin copiar arte:
  pasto de dos verdes con textura, hierba alta que se mueve al pasar, caminos de tierra
  con bordes que conectan los 7 entornos, arena, nieve con brillo, roca volcánica con
  grietas, acantilados con borde claro, árboles con copa y brillo, pinos, palmeras,
  cactus, troncos, piedras y flores.
- **Río** que cruza el mundo de norte a sur con orilla de espuma y **3 puentes de madera**
  para cruzarlo; **2 lagos** (selva y pradera/bosque) y mar al sur.
- Más arbustos de bayas (~600) y criaturas (~175) repartidos; solo se dibuja lo visible
  en cámara para que corra bien en el móvil.

## Relieve, montañas y cuevas
- **Relieve en todo el mapa:** mesetas y colinas en selva, bosque, pradera,
  playa, desierto (dunas) y volcán, con cara de acantilado de roca, borde claro
  arriba y sombra abajo. La pared bloquea el paso: se sube por **rampas de
  tierra con escalones** o siguiendo los **caminos**, que cruzan el relieve
  como senderos con escalones de piedra.
- **Cordillera Nevada** entre la nieve y el volcán (noreste del mapa): roca en
  la ladera, **pico nevado** arriba con mirador y narración al llegar, bayas
  escasas en la cima y criaturas fuertes (cabra montés, águila de la cima).
  El minimapa marca la montaña, el pico y las bocas de cueva.
- **3 cuevas entrables** caminando a su boca con letrero CUEVA: Cueva de la
  Montaña (pared sur de la cordillera), Cueva del Volcán (al sur de su meseta)
  y Cueva de la Selva (bajo la terraza de la selva). Adentro es oscuro con luz
  alrededor de Bulbasaur: cristales brillantes, charcos, estalagmitas,
  murciélagos y **hongos brillantes** que curan mucho más que una baya
  (se comen con B/C y se guardan en el inventario). La salida es la luz de
  abajo y regresas al mismo punto. En la cueva no hay día/noche.

## 🌐 Multijugador: todo el mundo compartido
- **Un solo mundo para todos** (sin salas, tipo MMO chiquito): todos los que
  entren con la misma URL de servidor se ven en el mismo mapa de 21600×16200,
  y también dentro de la misma cueva si coinciden en ella.
- **Cómo entrar:** en la pantalla de inicio escribe tu **nombre** y pega la
  **URL del servidor** (se guardan en tu teléfono), elige dónde naces y listo.
  Sin URL, o si el servidor no responde, el juego entra en **modo solo**
  automáticamente y nunca se rompe; reintenta conectarse un rato por si el
  servidor gratis estaba dormido.
- **Se sincroniza en tiempo real:** posición, dirección, animación
  (caminar/quieto/atacar/comer/dormir/herido), zona (mundo o qué cueva),
  nombre y nivel de cada jugador; contador de jugadores en línea en el HUD;
  puntitos amarillos de los demás en el minimapa; y **chat** con botón 💬 o
  tecla **Enter** (burbuja sobre la cabeza + cajita de mensajes).
- **Todavía local por jugador:** las criaturas salvajes y las bayas/hongos
  (cada quien pelea y come en su copia). Los jugadores sí son compartidos.
- **Servidor:** carpeta `servidor/` con `server.js` (Node puro, sin
  dependencias, WebSocket propio), `package.json` y `README.md` con el
  despliegue gratis paso a paso en Render desde el móvil (4 pasos). Límite:
  100 jugadores a la vez; no guarda datos personales. Ojo: el plan gratis
  duerme el servidor tras ~15 min sin jugadores y tarda ~1 min en despertar.
- La URL también puede dejarse fija en el código (constante `SERVIDOR_URL`
  al inicio de `template.html`) para que los amigos no tengan que pegarla.

## 🗺️ Mapa gigante (21600×16200)
- Pepeno pidió el mapa **tan grande como se pueda**: creció de 7200×5400 a
  **21600×16200** (3 veces por lado, **9 veces el área**). Cruzarlo caminando
  de lado a lado tarda ~1.8 minutos en línea recta (antes ~35 segundos), y
  explorando con hambre y peleas, varios minutos por viaje.
- **Por qué no más grande:** el límite no es el archivo (con generación por
  celdas, un mapa infinito pesaría lo mismo), sino el móvil y que el mundo no
  se sienta vacío: más grande = viajes eternos, jugadores que nunca se
  encuentran en el multijugador y minimapa ilegible.
- **Cómo no se traba:** la decoración, arbustos y sólidos se generan por
  **celdas de 480×480** con semilla determinista solo cerca de la cámara
  (caché máxima de 260 celdas); las criaturas son una piscina activa de
  máximo 22 cerca del jugador que se recicla al alejarte; el minimapa se
  pinta una sola vez y se copia; y los tiles calculan bioma/altura/camino
  una vez por frame en rejilla. En una vista 1280×720 se dibujan ~95-137
  objetos de decoración, igual que en el mapa chico.
- **Contenido a escala:** biomas mucho más amplios con **10 subzonas**
  descubribles con narración y XP (Selva Profunda, Bosque de Pinos, Pradera
  de Flores, Costa Larga, Desierto de Dunas, Tundra Helada, Tierras de Lava,
  Cordillera Nevada, Sierra del Bosque, Lago Cristalino), río más largo con
  **5 puentes**, **6 lagos**, **2 cordilleras con pico nivel 3** (la nevada y
  la del bosque), 18 mesetas con rampas, caminos largos (incluida la ruta de
  la costa y la del oasis) y **8 cuevas** repartidas, cada una con su tema de
  cristales y suelo (montaña, volcán, selva, bosque, pradera, desierto,
  costa y tundra).
- El servidor multijugador se actualizó a las coordenadas nuevas
  (x hasta 21600, y hasta 16200) y a las 8 zonas de cueva. Si ya habías
  desplegado el servidor, hay que volver a subir `servidor/server.js`.
- Verificado con `prueba_mapa_grande.js` (en la carpeta fuente): spawns en su
  bioma, puentes transitables, río/lagos/mar bloquean, y BFS en rejilla de
  60px confirma que desde la selva se llega a los 7 spawns, las 8 cuevas,
  los 2 picos y los 5 puentes (89.7% de celdas alcanzables; el resto es agua).

## Sprites de todos los Pokémon (PMDCollab)

- El 2026-12-17 Pepeno pidió sacar todos los Pokémon de
  https://sprites.pmdcollab.org/ y aprobó seguir tras el chequeo de seguridad.
  Se descargó el archivo oficial del repo PMDCollab/SpriteCollab por HTTPS
  (934 MB) y se extrajeron solo datos (png/xml/txt/json/md), sin ejecutar
  nada del repo.
- Guardado en `~/workspace/mundo_natural/sprites_pmd/`: una carpeta
  `NNNN-nombre/` por Pokémon (1025 carpetas; los 37 sin sprite traen solo
  retratos), con hojas `*-Anim.png`, `AnimData.xml`, variantes (shiny,
  formas, género) y retratos 40×40. Crudo tal cual; la limpieza se hace al
  meter cada uno al juego.
- **Cobertura real: 988 de 1025 con sprite de animación; 969 con Idle+Walk
  en forma base (jugables ya); 228 con las 6 clave
  Idle/Walk/Attack/Hurt/Eat/Sleep; 37 sin sprite** (lista en el índice; los
  37 sí tienen retratos). 19 tienen sprite pero parcial o solo en variante
  (p. ej. Miraidon solo Low_Power, Pyroar solo hembra, Falinks por partes).
- Índice cruzado con la base de biomas (bioma, subzona, comida,
  comportamiento, animaciones, variantes, autores): `INDICE.json` e
  `INDICE.md` en esa carpeta, copia en `sprites_pmd_INDICE.md` junto a este
  archivo. Créditos por Pokémon en `CREDITOS.md` de esa carpeta.
- **Licencia/créditos al publicar:** uso libre para fangames **no
  comerciales** con crédito apropiado; gráficos personalizados CC BY-NC 4.0;
  sprites marcados CHUNSOFT son oficiales de Spike Chunsoft. Incluir los
  créditos en el juego y no venderlo ni ponerle anuncios.
- Siguiente paso: meterlos por bioma usando la base de biomas (spawn según
  bioma/subzona, comida que busca, comportamiento), empezando por los 969
  jugables; para los que no tengan Eat/Sleep/Attack se reutilizan animaciones
  cercanas (p. ej. Swing/Double) o se deja el hueco.

## 🐾 Pokémon por bioma (988 especies en el juego)

- **Entraron 988 de 1025 Pokémon** con sprite PMD. Los 37 sin sprite en
  PMDCollab quedan fuera por ahora (solo tienen retrato; lista en el índice
  de sprites). 4 sin forma base se rescataron de su variante (Pyroar hembra,
  Falinks, Gimmighoul Roaming, Miraidon Low_Power).
- **Naces al azar, sin elegir 🎲:** eliges tu nombre y dónde naces, y el
  destino te asigna un Pokémon de ese entorno según la Pokédex: forma
  inicial de su línea evolutiva, ponderado por rareza (comunes más seguido
  que raros) y **nunca legendario ni mítico**. Sin rejilla, sin buscador y
  sin botón de cambiar: sale la revelación («El destino te hizo nacer
  como… ¡Bulbasaur!») con su línea evolutiva y qué come, y entras con el
  botón «Nacer». Líneas posibles por entorno: selva 14, bosque 95,
  pradera 102, playa 56, desierto 9, nieve 79, volcán 23.
- **Salvajes reales por bioma:** las criaturas dibujadas por código fueron
  reemplazadas por Pokémon que aparecen según el bioma/subzona/cueva donde
  estás, ponderados por rareza (comunes seguido, raros poco, legendarios y
  míticos casi nunca, con narración especial). Ninguno aparece fuera de su
  bioma. Nombre visible al acercarte y barra de vida al pelear.
- **Comportamiento según la base:** pacíficos pastan y se detienen a comer;
  tímidos huyen si te acercas; depredadores persiguen de lejos y
  territoriales solo si entras a su zona; nocturnos salen sobre todo de
  noche; los de cueva viven en las cuevas; los acuáticos nadan en
  río/lagos/mar sin salir del agua. Al derrotarlos dan XP y a veces una baya
  (más seguido si su dieta es bayas/néctar/plantas/insectos).
- **Todo dentro del HTML (versión local):** las 988 hojas, los datos de
  especies y las miniaturas van embebidos en base64 dentro de un solo
  `index.html` de ~26 MB que sigue existiendo en local. Cada hoja solo
  se decodifica a imagen cuando ese Pokémon aparece cerca o lo eliges
  (caché de 40, libera las más viejas/lejanas).
- **En GitHub va partido por límite de subida:** ni el HTML único de
  26 MB ni la versión ligera de 15.4 MB se pudieron subir de una pieza
  (error 413), así que en el repo el juego es `index.html` (~0.87 MB,
  código + datos ligeros) + `datos_sprites_1.js` … `datos_sprites_5.js`
  (~3.4 MB o menos cada uno, 988 Pokémon entre todos), cargados en
  orden antes de arrancar. Publicado en GitHub Pages funciona igual;
  si falta un archivo de sprites, sale un aviso amable y el juego sigue
  (esos Pokémon se ven como sombra).
- **Multijugador:** la especie de cada jugador se sincroniza (el servidor
  valida el número 1-1025). Si ya desplegaste el servidor, vuelve a subir
  `servidor/server.js`.
- **Créditos en el juego:** pantalla de inicio y de revelación muestran
  "Sprites PMD Sprite Collab · CC BY-NC 4.0 · fan game gratuito, sin fines
  comerciales". No vender ni poner anuncios.
- Verificado: `node --check` cliente y servidor; prueba de pools
  (`prueba_pools.js`, 4000 nacimientos por contexto: ninguno fuera de su
  bioma, nocturnos mucho más de noche); prueba multijugador con especie
  sincronizada; vistas `vista_previa.jpg` (pradera) y `vista_volcan.jpg`
  compuestas con las hojas reales. No ejecutado en navegador real: conviene
  abrirlo en horizontal y confirmar el nacimiento aleatorio y la fluidez.


## 🌿 Ecología viva (caza, rivalidades, simbiosis, comensalismo, manadas)

Todos los Pokémon salvajes hacen algo todo el tiempo, según su especie,
la hora y su hambre. Solo se simulan los cercanos al jugador (máx. 30),
así el mapa gigante no cuesta nada. Iconitos sobre la cabeza muestran
qué están haciendo (🍒 comida, 💧 beber, 💤 dormir, ❤️ cariño/juego,
💢 rivalidad, ❗ peligro) y de vez en cuando la narración cuenta el
proceso que estás presenciando, estilo documental.

- **Vida diaria:** buscan su comida según la base de datos (bayas en
  arbustos de verdad, néctar en flores, peces en la orilla, insectos,
  minerales, hongos en cuevas), pastan, beben en río/lago, duermen de
  noche (los nocturnos de día), se asean, juegan a saltitos, migran en
  grupo y cuidan a sus crías.
- **Caza:** los depredadores con hambre acechan (👀) y persiguen presas
  de su bioma (herbívoros/insectos/peces más chicos), que huyen en
  zigzag y a veces escapan. Si cazan, la presa se desmaya con
  estrellitas (sin gore) y el cazador come y descansa. Tú también
  puedes ser presa de un depredador hambriento, y puedes interrumpir
  una cacería pegándole al cazador.
- **Rivalidades:** territoriales y depredadores del mismo nicho se
  encaran (💢), pelean por territorio/comida y el perdedor huye sin
  morir. Pares curados: Zangoose-Seviper, Heatmor-Durant,
  Mightyena-Lycanroc, Persian-Mightyena, Mandibuzz-Braviary, etc.
- **Simbiosis/mutualismo:** parejas que se buscan, se siguen (❤️) y se
  defienden si atacan a una: Mantine-Remoraid, Slowpoke/Slowbro-
  Shellder, Combee-Cutiefly, Ribombee-Comfey, Alomomola-Luvdisc,
  Finneon-Lumineon, Tandemaus-Maushold, Wishiwashi en banco.
- **Comensalismo:** oportunistas (Murkrow, Meowth, Nickit, Skwovet…)
  siguen a depredadores y Pokémon grandes sin dañarlos y comen las
  sobras tras una caza. **Parasitismo suave:** fantasmas/bichos chicos
  se pegan un rato a uno grande y le roban un poquito de energía
  (🌀, sin matarlo).
- **Manadas:** las especies sociales (Tauros, Mareep, Wooloo,
  Poochyena/Mightyena, Houndour, Combee, Zubat en cuevas, Wishiwashi,
  Tandemaus…) nacen en grupos de 3-7 con líder y crías más chicas,
  se mueven juntos sin encimarse, huyen juntos y los adultos se ponen
  entre el depredador y las crías. Los solitarios siguen solos.
- **Multijugador:** los jugadores y su especie son compartidos; los
  salvajes y su ecología siguen siendo locales por jugador (cada quien
  ve su propia naturaleza), igual que bayas/hongos.
- Verificado: `prueba_ecologia.js` simula caza (acecha, huida, captura
  o escape), cohesión de manada, seguimiento simbiótico, rivalidad sin
  muertes y comensalismo con datos reales; costo ~0.3-0.5 ms por frame
  con 30 activos. No ejecutado en navegador real.

## 🧬 Evolución: naces chiquito y evolucionas

No eliges Pokémon: naces al azar en la forma inicial de una línea
evolutiva de tu entorno, sin legendarios ni míticos, y evolucionas jugando al llegar al nivel de tu línea (Bulbasaur → Ivysaur
Nv.16 → Venusaur Nv.32). Piedra/intercambio/amistad se simplifican a
nivel + condición visible (noche, agua, cueva, volcán, amistad…); Eevee
elige entre sus 8 ramas. Los salvajes también evolucionan si sobreviven
y comen, y las formas finales son raras y fuertes, más en montaña/cueva.

## 🌱 Pasto estilo Esmeralda con degradado por ambiente

Pasto recreado por código como la referencia: base clara, matitas
oscuras en patrón desfasado y puntitos, con el color cambiando por
ambiente (pradera viva, bosque profundo, selva oscura, playa
amarillenta, desierto seco, nieve escarchada, volcán quemado),
degradado suave entre biomas y bordes de árboles redondos en fila
donde el bosque/selva toca otro ambiente, sin tapar caminos ni spawns.
suave (mezcla hacia el vecino) y manchas de luz/sombra por zonas, en
vez de corte seco. Donde el bosque o la selva tocan otro ambiente se
forma un borde de árboles redondos en capas, en fila y con colisión,
sin tapar caminos, spawns ni cuevas. Verificado con
`prueba_pasto.js` (patrones, ruido continuo, bordes sin encerrar).

## ✨ Sprites nítidos, salto y tamaños reales (2026-12-17)

- **Adiós borroso/bugueado:** las 988 hojas se reconstruyeron desde
  PMDCollab a **resolución completa y sin pérdida**, con las 7
  animaciones (quieto, caminar, atacar, herido, comer, dormir y
  **saltar/Hop**) en 8 direcciones y todos sus cuadros. Antes, en la
  versión de GitHub, ataque/comer/herido/dormir iban a mitad de
  resolución y con cuadros recortados para caber en un archivo, y la
  escala fraccionaria hacía píxeles disparejos. Ahora el lienzo va a
  resolución real del dispositivo (DPR), sin suavizado
  (`imageSmoothingEnabled=false`, `image-rendering:pixelated`),
  posiciones redondeadas y escala en pasos de 0.5. El ancla es la real
  de PMD (centro del cuadro + línea de suelo), así el cuerpo ya no se
  desplaza entre animaciones. En GitHub los datos van partidos en
  `datos_sprites_1..N.js` (<3.5 MB cada uno) para no degradar nada.
- **Salto:** tecla **Espacio** o botón **S** en pantalla (junto a
  A/B/Z en horizontal). La sombra se queda en el suelo y aterrizas
  donde está tu sombra; saltar **no** cruza acantilados ni agua (las
  colisiones mandan igual). Los salvajes saltan jugando y huyendo con
  su animación Hop real. X sigue siendo atacar.
- **Tamaños reales según Pokédex:** altura y peso de las 1025 especies
  en `pokedex_biomas/tamanos.json` (PokéAPI). En pantalla la altura
  va en proporción real acotada para jugar: 42px × (altura/0.7)^0.45
  (Bulbasaur 0.7 m = 42px; Joltik 0.1 m ≈ 18px; Charizard 1.7 m ≈
  63px; Onix 8.8 m ≈ 131px; Wailord 14.5 m ≈ 164px, tope 170px).
  Jugador y salvajes con la misma escala; crías de manada a mitad del
  adulto. Los grandes tienen más vida/daño y hambre, los chicos son
  un poco más lentos; la revelación de nacimiento muestra 📏 altura
  y ⚖️ peso.

## Mapa más grande + red de agua (SIN SUBIR todavía)
- El mundo creció a **32400×24300** (1.5× por lado, 2.25× área) con la
  geografía escalada de forma consistente; el costo por frame sigue
  dependiendo de la vista, no del tamaño del mapa.
- **Mucha más agua (10.3% → 19.4% de la superficie):** red de 11
  afluentes que unen lagos con el río principal y el mar (con puentes
  donde los cruzan los caminos y 2 cascadas), Pantano de la Selva con
  nenúfares/juncos y orilla fangosa, Humedal de la Pradera, Lago Helado
  con hielo transitable en el borde, lagos y lagunas nuevos en
  bosque/pradera/selva, manantiales de montaña, 2 oasis con palmeras en
  el desierto, bahías en la costa, mar del sur más grande y una franja
  de mar al este (Bahía del Amanecer).
- **Vida acuática por tipo de agua** (solo nadadores, según datos
  reales): dulce (Magikarp, Goldeen, Poliwag, Psyduck, Lotad…), mar
  (Tentacool, Wailmer, Wingull, Shellder…), pantano (Lotad, Surskit,
  Wooper, Croagunk…), helada (Seel, Spheal, Piplup…), oasis (Marill,
  Wooper, Lotad…). Manadas de peces, depredadores acuáticos y comida
  peces/algas en el agua. Nacer en la playa da mucha más probabilidad
  de ser un Pokémon acuático.
- Verificado con BFS terrestre desde cada spawn (sin nadar se llega a
  spawns, cuevas, picos y los 10 puentes) y BFS nadador por la red de
  agua principal (`prueba_mapa_agua.js` en la carpeta fuente).
- **Estado: SIN SUBIR.** Esta versión está lista en local
  (`index.html` + `datos_sprites_1.js` … `datos_sprites_10.js`, cada
  uno <3.5 MB) y se publicará cuando Pepeno lo pida.

## 🏔️ Montañas colosales (SIN SUBIR todavía)
Cordillera Colosal de 6 pisos hasta las nubes, Sierra Colosal de 5,
cráter del volcán, senderos en zigzag, puentes colgantes entre picos,
cascadas, nieve progresiva, vida de altura (roca/hielo/volador),
viento y frío arriba con hambre más rápida y mirador con XP en la cima.
Esta versión está lista en local y se publicará cuando Pepeno lo pida.

## 🧗 Escalada tierra/roca
Los Pokémon de tipo tierra (y roca) trepan las paredes de los
acantilados directamente, sin sendero: despacio, con polvo y
piedritas, y da más hambre. Los salvajes también escalan y pueden
escapar de un depredador refugiándose en la pared. La pantalla de
nacimiento avisa si tu Pokémon escala.

## ⛏️🕳️ Cuevas y excavar (2026-12-17)
- Interpretación: Pepeno pidió «cuevas y excavar, y si está el Pokémon
  sobre una cueva». Se tomó como: entradas ocultas tapadas con tierra que
  se abren excavando justo encima (suena hueco abajo y bajas a la cueva).
- **18 cuevas** (antes 8): 10 nuevas en sierra, bosque, pradera, costa
  este y selva, cada una con tema de cristales/suelo y vida de cueva
  mezclada con la de su zona. **4 ocultas** (Selva, Bajo la Pradera,
  Lago Este y del Tesoro): montículo agrietado, aviso «¡Se escucha hueco
  abajo!», no salen en el minimapa hasta abrirlas; si no excavas, las
  marcas con una X roja. Adentro: hongos que curan mucho, **minerales**
  para excavar con E y comer, y **tesoro de bayas raras** al fondo
  (seguro en las ocultas).
- **Excavar con E / botón E** (142 especies: tipo tierra/roca + garras
  curadas Sandshrew, Diglett, Drilbur, Bunnelby…): madriguera propia 🏠
  para dormir seguro (recupera mucha más vida, hambre baja lento,
  depredadores no entran) y guardar/sacar bayas; **túnel corto bajo el
  agua** mirando hacia el río/lago (cruzas sin puente ni nadar);
  minerales/raíces comestibles al excavar. La revelación de nacimiento
  dice si tu Pokémon excava.
- Salvajes excavadores cavan su madriguera, duermen en ella y se meten
  bajo tierra huyendo: el cazador pierde su rastro (solo se ve el
  montículo con la Z). Dormir en cueva también cura más.
- Verificado con `prueba_cuevas_excavar.js` (CUEVAS-EXCAVAR OK: 18
  cuevas/4 ocultas en tierra firme y alcanzables sin nadar por BFS,
  142 excavadores, túnel bajo agua posible) y el resto de pruebas en
  verde. GIF: `excavando_cueva.gif` (Sandshrew abriendo la entrada
  oculta, composición con frames reales).
- **Estado: SIN SUBIR** (Pepeno: «Son siubirlo»). Local un solo HTML +
  `repo_git/` listos para cuando diga «súbelo».

## 🕳️🍽️ Cuevas extendidas bajo todo el mapa + más comida (2026-12-17)
- **Red subterránea oculta bajo TODO el mapa**: las **34 bocas** de cueva
  (14 visibles con letrero + **20 ocultas** tapadas con tierra, repartidas
  por selva, bosque, pradera, playa, desierto, nieve y volcán) están
  unidas por galerías en las mismas coordenadas del mundo: entras en la
  pradera y puedes salir en el bosque, la montaña o el desierto sin ver
  el sol. Minimapa subterráneo con galerías, cámaras y bocas.
- **6 cámaras**: Cristales, **Lago Oscuro** y **Río Oscuro** (agua bajo
  tierra: los acuáticos nadan ahí), Cámara Helada y las profundas
  **Caverna Profunda** y **Cámara de Magma** (nivel 3: especies raras y
  fuertes, tesoro de bayas doradas, hongos dorados y cristales).
- Salidas ocultas se abren excavando desde arriba **o desde abajo** con E.
  Vida subterránea por profundidad (manadas de Zubat, depredadores de
  cueva) y multijugador en la zona `subterraneo` compartida.
- **26 tipos de comida** según dieta Pokédex y bioma: bayas azules, rojas
  (curan más) y doradas (XP + velocidad), fruta, plátano, coco, nueces,
  semillas, néctar, miel, raíces, hierbas, tuna de cactus, hielo, nieve,
  carbón, minerales, cristal comestible, hongos y hongos dorados, algas,
  peces chicos y grandes, insectos, energía del sol y restos. Nodos de
  comida crecen en cada ambiente, **inventario** con iconos (si estás
  lleno guardas en vez de comer), tu dieta aprovecha mejor su comida y
  los salvajes buscan la suya específica.
- Verificado con `prueba_subterraneo_comida.js` (SUBTERRANEO-COMIDA OK:
  BFS subterráneo conecta las 34 bocas y 6 cámaras, 26 comidas válidas,
  todas las dietas con comida) y el resto de pruebas en verde.
- **Estado: SIN SUBIR** (Pepeno no ha dicho «súbelo»). Local un solo HTML
  + `repo_git/` listos; solo cambiaron `repo_git/index.html` y este README.

## 💢 Más agresividad (2026-12-17)
- Niveles por especie: 611 tranquilos, 192 territoriales, 158 agresivos
  y 27 muy agresivos (Primeape, Gyarados, Sharpedo, Tyranitar, Garchomp,
  Hydreigon, Krookodile, Pangoro, Fearow…).
- Territorio marcado (círculo rojo + arañazos); aviso gruñendo con 💢 y
  embestida si invades o te acercas a su cría/comida. Ataque en grupo
  (Beedrill, Spearow…), nocturnos más bravos de noche, contraataque si
  los atacas, más XP al derrotarlos. Huir/esconderse/nadar/escalar
  funciona y vuelven a su territorio.
- Verificado con `prueba_agresividad.js` y el resto de pruebas en verde.
- **Estado: SIN SUBIR** (Pepeno no ha dicho «súbelo»). Solo cambiaron
  `index.html` y este README; los 10 `datos_sprites_*.js` idénticos.

## ⚔️ Ataques, debilidades/resistencias y estadísticas (2026-12-17)
- **103 ataques** en español con tipo, categoría físico/especial/estado,
  potencia, precisión, enfriamiento propio y efectos (quemadura,
  veneno, parálisis, ralentiza, dormir/congelar, drenaje que cura y
  mejoras como Danza Espada, Agilidad, Fortaleza y Acua Aro). Aprendes
  por tipo y nivel (naces con Placaje, Ataque Rápido y el ataque de tu
  tipo; mejores a Nv.7/14/22/32/44/58/74), máximo 4 equipados: **Q** o
  **1-4** cambian de ataque, botón **⚔️** en móvil, chip en el HUD con
  ataque/tipo/potencia. Alcance según el ataque: frontal corto,
  disparo/rayo largo o alrededor contra varios.
- **Tabla de tipos clásica** ×2/×0.5/×0 con duales que se multiplican
  (hielo ×4 contra planta/volador; eléctrico no afecta a tierra), con
  «¡Es muy eficaz!», icono del tipo y daño flotante.
- **Estadísticas base reales** (PokéAPI) de las 988 especies
  (PS/Atq/Def/AtqEsp/DefEsp/Vel) en nacimiento, HUD, subir de nivel y
  evolucionar; daño con fórmula estilo juegos (nivel, potencia,
  Atq/Def o AtqEsp/DefEsp, STAB ×1.5, efectividad) y vida máxima desde
  tu PS + nivel.
- Los **salvajes tienen nivel** (etapa/rareza/zona; visible junto a su
  nombre) y pelean con sus ataques: agresivos/depredadores buscan
  ventaja de tipo contra ti y contra su presa, tranquilos usan
  Placaje. Efectos de estado con icono para todos, sin gore; ecología
  y multijugador intactos.
- **Créditos y licencia:** catálogo de ataques y tabla de tipos
  adaptados de **PokéSurvivor de JPTER78**
  (https://github.com/JPTER78/pokesurvivor), licencia **PolyForm
  Noncommercial 1.0.0** (uso no comercial con atribución).
  Required Notice: Copyright 2026 JPTER78 (https://github.com/JPTER78/pokesurvivor)
  Estadísticas base: PokéAPI.
- Verificado con `prueba_ataques.js` y el resto de pruebas en verde
  (ecología aleatoria falla a veces como antes); `node --check` del
  juego y los datos. Foto: `vista_ataques.jpg` en local.
- **Estado: SIN SUBIR** (Pepeno no ha dicho «súbelo»). Solo cambiaron
  `index.html` y este README; los 10 `datos_sprites_*.js` idénticos.

## 🌦️ Terreno rico, climas y desastres naturales (SIN SUBIR)
- Terreno por bioma: flores, helechos, charcos, dunas, conchas,
  grietas de lava que queman, huellas/cristales de hielo, reflejos en
  el agua, sombras de nubes, hojas/polen, luciérnagas y ceniza.
- 9 climas según bioma/hora/altura (sol, nublado, lluvia, tormenta con
  rayos, niebla, nevada, arena, calor, viento) con efectos en ataques
  (lluvia: agua ×1.5 y fuego ×0.5; sol al revés), velocidad, visión,
  hambre y comportamiento de los salvajes, que se refugian o salen
  según el tiempo.
- 7 desastres ocasionales con aviso (terremoto que abre una cueva
  oculta, erupción, inundación, sequía, huracán, avalancha e incendio
  que la lluvia apaga), refugio en cueva/madriguera/agua/altura según
  el desastre, sin gore, y recuperación del terreno con comida nueva.
- Verificado con `prueba_clima_desastres.js` y el resto de pruebas;
  `node --check` del juego y los datos. GIF: `vista_clima.gif` en local.
- **Estado: SIN SUBIR** (Pepeno no ha dicho «súbelo»). Solo cambiaron
  `index.html` y este README; los 10 `datos_sprites_*.js` idénticos.

## 🏠🎒 Refugios e inventario (sin subir todavía)
- Recolecta **materiales** de tu bioma (ramas, hojas, piedras, lodo,
  seda, hielo, huesos, conchas, troncos, coral) caminando sobre ellos
  o atacándolos, y construye tu **refugio con R** (botón 🏠 en móvil):
  nido, madriguera reforzada, iglú, cabaña de hojas, tipi, refugio de
  piedras, nido en el árbol, coral, telaraña o huesos según tu
  especie y bioma.
- Tu refugio es tu hogar: dormir ahí cura más y protege de clima y
  desastres, tiene **cofre**, se **mejora a nivel 3** y se **repara**
  tras un desastre. Si te desmayas cerca, despiertas en casa.
- **Inventario con I** (botón 🎒): comida, materiales y objetos
  especiales, con capacidad según tu tamaño y fuerza. Los salvajes
  también cargan cosas, tienen su refugio, lo defienden y los
  comensales pueden robarte comida.

## 🎬 Eventos documentales por bioma (sin subir todavía)
- Como los TikToks de Los Archivos del Profesor Oak, pero en **todos
  los biomas**: 48 eventos (4 por bioma: selva, bosque, pradera,
  playa, desierto, nieve, volcán, montaña, río, mar, pantano y
  subterráneo) con fases, protagonistas y narración documental.
  Duelos de gigantes (Tyranitar vs Aggron), el tesoro de gemas de
  Sableye disputado por Garchomp, Aron evolucionando tras sobrevivir,
  rescates de crías, migraciones, nacimientos y fiestas.
- Sigue la ✨ del minimapa: puedes mirar (XP), ayudar a un bando
  atacando al antagonista, rescatar a la cría o robar el tesoro.
  Uno cada pocos minutos cerca de ti, sin gore.

## ✨ Sprites de ataques (sin subir todavía)
- Cada uno de los **103 ataques** ahora se ve con su sprite pixel-art
  (llama, gota, burbuja, hoja, rayo, fragmento de hielo, roca,
  telaraña, garra, mandíbulas, sombra, corazón…), coloreado por tipo
  y animado según el ataque: proyectil con estela, rayo, golpe,
  aura, nova, cono, meteoros, remolino o mejora. Lo usan el jugador
  y los salvajes. Formas y paletas adaptadas de **PokéSurvivor de
  JPTER78** (PolyForm Noncommercial; ver créditos).
- **Estado: SIN SUBIR** (Pepeno no ha dicho «súbelo»). Solo cambiaron
  `index.html` y este README; los 10 `datos_sprites_*.js` idénticos.

## 🌄 Terreno estilo Pokémon Reloaded/GBA (sin subir todavía)
- Todos los entornos con terreno pixel-art nuevo: selva, bosque,
  pradera con flores, playa con conchas, desierto con dunas, nieve
  con cristales, volcán con basalto y grietas de brasa, mar y río
  con olas animadas, pantano con nenúfares, lago helado con
  grietas, caminos de tierra/piedra, montaña roca→nieve por
  altura, acantilados con estratos, orillas escalonadas y
  subterráneo de losas y roca. Árboles, pinos, palmeras, cactus,
  hierba alta y flores también en pixel-art, con el degradado de
  color por ambiente de siempre.
- Crédito: terreno **recreado por código** en Mundo Natural,
  inspirado en la estética GBA de **Pokémon Reloaded** (fangame de
  F3R; cliente Android de Klisee). El APK oficial es solo el
  emulador y no trae tiles, así que ningún asset salió de ahí.
  Fan game gratuito, sin fines comerciales.
- **Estado: SIN SUBIR** (Pepeno no ha dicho «súbelo»). Solo
  cambiaron `index.html` y este README; los 10
  `datos_sprites_*.js` idénticos.

## 🎮 Menú, carga, guardado e interacciones (sin subir todavía)
- **Menú principal** con fondo de bioma animado y Pokémon caminando:
  Jugar/Continuar, Nueva partida, Cómo jugar, Álbum y Créditos.
- **Pantalla de carga** con barra de progreso real por etapas
  (Pokédex, sprites, entorno, minimapa, ecología) y tips
  documentales del Profesor Oak.
- **Guardado en 3 ranuras** en tu navegador: continúa donde ibas
  (posición, nivel, refugio y cofre, mochila, ataques, hora del
  día, incluso bajo tierra). Guardado automático cada minuto, al
  dormir y al salir; manual en pausa (P). Exporta/importa tu
  partida como archivo JSON para llevarla a otro aparato.
- **Más interacciones** con F o el botón ✋: acaricia y da comida a
  los salvajes para ganar amistad ❤️, un compañero puede seguirte
  🐾, empuja rocas 🪨, sacude árboles 🌳, pesca en la orilla 🎣,
  duerme junto a otros 😴, marca lugares en el minimapa 📍 (M) y
  colecciona los eventos documentales en tu álbum 🎬 (L).
- **Estado: SIN SUBIR** (Pepeno no ha dicho «súbelo»). Solo
  cambiaron `index.html` y este README; los 10
  `datos_sprites_*.js` idénticos.

## 🌊🪽🗺️ Agua inmersiva, vuelo y mapa más grande (SIN SUBIR)

- **Agua viva:** oleaje con espuma que avanza por la orilla, mareas
  según la hora, crestas, fondo visible con algas y corales,
  reflejos de sol/luna, burbujas, salpicaduras, estela, corrientes
  que empujan al nadar (río, remolinos 🌀, tormenta) y vida
  acuática: peces saltando, bancos, tortugas, tentáculos y aves
  pescando. Cascadas con niebla y arcoíris.
- **Vuelo 🪽:** 212 especies vuelan con **V** o el botón **🪽**
  (Espacio/S = altura bajo/alto), sobre agua, acantilados y
  montañas, con más hambre y tormenta que obliga a bajar. Los
  salvajes migran en V, cazan desde el aire y escapan volando.
- **Mapa 43200×32400:** continente este (tundra, glaciar, bambú,
  sabana, cañón rojo), continente sur (manglar, arrecife de coral),
  isla volcánica y archipiélago, unidos por puentes de tierra.
  12 entornos de nacimiento, 41 cuevas con Gran Cámara de Cristal
  y 64 eventos documentales en 20 biomas.
- **Estado: SIN SUBIR.** `index.html` (~1.63 MB) + 10
  `datos_sprites_*.js` (<3.5 MB cada uno) regenerados en local;
  se publica cuando Pepeno diga «súbelo».

## 🤿 Profundidad del agua y buceo (SIN SUBIR)

- **4 niveles:** orilla somera (fondo visible), agua media, agua
  profunda (sombras grandes) y abismo en mar abierto (oscuro, con
  lucecitas de Lanturn). Degradado de color y minimapa de
  profundidad.
- **Buceo con G o botón 🤿:** acuáticos fuertes hasta el abismo,
  anfibios a lo profundo, con barra de aire 🫧, presión que da
  hambre y velo submarino con rayos de luz. Tesoros hundidos 🦪,
  cuevas submarinas y la sombra enorme que sube desde abajo…
- **Estado: SIN SUBIR.** Solo cambió `index.html`; los 10
  `datos_sprites_*.js` idénticos. Se publica cuando Pepeno diga
  «súbelo».

## 🌄 Fondos e iconos de Pokémon Reloaded (SIN SUBIR)

- 16 fondos de batalla «realistic» de **Pokémon Reloaded (F3R)**
  —selva, playa, volcán, glaciar, cueva, mar…— como fondo del menú
  principal (rotan) y de la pantalla de nacimiento según tu
  entorno, más los iconos de categoría físico/especial/estado en
  el chip de ataque. Uso no comercial, con créditos a F3R.
- **Estado: SIN SUBIR.** Solo cambió `index.html`; los 10
  `datos_sprites_*.js` idénticos. Se publica cuando Pepeno diga
  «súbelo».

## ⚔️🌄 Reloaded descompilado: sprites de ataques + suelos (SIN SUBIR)
- Ejecutable GameMaker 8.0 de Pokémon Reloaded The Last Beta 1.9.3.2
  descompilado (gamedata descifrado, sin ejecutar el juego): 3900
  sprites y 270 backgrounds catalogados.
- Los 103 ataques usan sprites reales de efectos de Reloaded
  (Llamarada, ChorroAgua, Hoja, Rayo, BolaSombra…) y cada bioma su
  suelo `bck_*` real. Crédito a F3R, uso no comercial.
- **Estado: SIN SUBIR.** Solo cambió `index.html`; los 10
  `datos_sprites_*.js` son los mismos de la vuelta anterior. Se
  publica cuando Pepeno diga «súbelo».

## 🌄 Terreno generado desde tiles de Reloaded (SIN SUBIR)
El terreno se genera desde los tiles bck_* reales de Pokémon Reloaded
(F3R, uso no comercial con crédito): base espejada sin costuras,
parches del mismo tile, variantes recoloreadas por bioma, caminos,
roca de montaña y cuevas con tiles reales, transiciones entre biomas
con el tile vecino, orilla bck_playa y acantilados con roca real.

## ⚡ Lag y bugs (SIN SUBIR)
Arreglo de rendimiento y bug de caminos/afluentes invisibles (`distSegmento` duplicada), caché de geografía por tile, decor pre-renderizada, HUD/minimapa con throttle y DPR adaptativo. Pendiente de publicar hasta que el autor diga «súbelo».
