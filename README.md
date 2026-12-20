## 🌊🤿 Agua limpia y fondo de verdad (2026-12-20)

- Fuera el efecto del agua: sin olas, sin espuma, sin olitas brillantes.
- Relieve hacia el fondo: escalones cada vez más oscuros al alejarse de la orilla.
- Siempre bajas solo, sin presionar nada, hasta el fondo y sin subir solo; sales volviendo a lo bajito.
- Terrenos sin capa de flores ni pasto encima: suelo limpio.

## 🦀🌊 Manglar de verdad (2026-12-20)

- Fauna propia del manglar: cangrejos y de lodo (Krabby, Corphish, Clauncher, Crabrawler, Lotad, Surskit, Tympole, Wooper, Mudkip y más), también al nacer ahí.
- Terreno húmedo como la foto: lodo café con manchas de agua grandes e irregulares, sin círculos.
- Árboles nuevos de raíces grandes (3 tamaños de la plantilla), hundidos en el lodo y sin círculo debajo.
- En el menú de pausa: botón 🦀 Aparecer en el manglar.

## 🗺️🏝️ Mapa nuevo: isla inicial (2026-12-20)

- Mundo 50% más ancho, continente natural rodeado de mar, cada bioma en su región separada con bordes difuminados y nombres.
- Playa en la orilla, desierto al sur, manglar en la costa oeste; sin lagos regados, un río serpenteante, montañas solo en su región.
- Isla inicial tipo Albion: salvajes nivel 1-20, primera línea evolutiva y pocos de segunda. 12 nacimientos verificados en su bioma.
- Árboles por bioma actualizados (pantano, montaña y glaciar ya tienen).

## 🏠🫐🌫️ Casas de todos los biomas + bayas + neblina/mapa (2026-12-20, SIN SUBIR)

## 🧱✨ Colisiones y sprites nítidos (2026-12-20)

- Colisiones con tamaño real: árbol, pino, palmera, cactus, bambú, roca, acantilado y arbusto; piedras y rocas con musgo ya chocan; arbustos sin colisión duplicada; árbol caído sin colisión invisible.
- Sprites: cada atlas con su clave de caché (antes podía salir el sprite de otro atlas), dibujo a tamaño exacto sin estirar, caché más grande.


## 🌿⛰️🌊 Terreno suave, montañas y mar en pisos (2026-12-20)

- Terreno simple y bonito tipo foto: colores suaves por bioma, sin caminos de cuadros ni cuadrícula, camino de tierra que se funde con el pasto, casi sin flores.
- Montañas en pisos/escalones con rampas; mar invertido en pisos hacia abajo, piedras solo en el fondo.
- Vegetación corregida: nada en rampas ni verde arriba en la montaña.
- Casas de un solo cuarto, más grande por nivel. Hitbox afuera de refugios para entrar caminando.
- Golpe normal sin impulso; dormido inmune (te despiertan a golpes); sin hoyo feo, sin tronco caído, sin cristales morados, menos frutas, bayas dentro de la copa, puente sin escalera, solo recursos con sprite.


## 🌍🚪⛶ Terrenos, pantalla limpia y botón ENTRAR (2026-12-20)

- Fuera refugios antiguos que parecen casas (cabaña, tipi, iglú
  genérico, nido/telaraña viejos): solo refugios de animal por
  bioma, y los guardados viejos se convierten solos.
- Menos flores y terreno sin saturar; sin troncos caídos de
  decoración; todos los elementos solo en su bioma, sin agua,
  caminos, cuevas, bordes de acantilado ni encimes.
- El árbol derribado cae con su mismo sprite, poco a poco.
- Menos textos tapando la pantalla; botón 🚪 ENTRAR/SALIR aparte
  (tecla T), 🏠 solo construir; Golpe sin impulso; modo pantalla
  completa ⛶; pisos de casas dentro de la pared.

## 🏠💢🎒 Casas de todos los biomas + HUD inventario/cofre + refugios ajenos (2026-12-20)

- Casas de volcán, pantano, montaña, bambú, arrecife, manglar y sabana (4 tipos x 3 niveles + interior, solo en su bioma); isla volcánica usa las del volcán y archipiélago las de playa. Ya todos los biomas tienen refugio.
- Interiores con más piso, colisión en paredes/cama/cofre/fogata, tamaño distinto por nivel y crafteo con madera o los materiales que se ven. Fuera los panales de miel raros.
- Arreglo decor/biomas + piedras sólidas + bajar al fondo del mar, 64 bayas en árboles/arbustos, 24 arbustos nuevos, neblina suave y minimapa chico centrado.
- Ítems stackeables en espacios de 99 (54 ítems), no se pueden tirar: el HUD de Pepeno muestra la foto del ítem y cuántos tienes, uno para el inventario y otro para el cofre, casillas centradas.
- Cofre general de montículo con tapa de pasto, cerrado y abierto.
- Puedes entrar a los refugios de los demás: el dueño (o toda su manada) está adentro y te ataca; si sales, te persigue afuera.

  (nivel 1/2/3 + interior, solo en su bioma): volcán, pantano,
  montaña, bambú, arrecife, manglar y sabana. Isla volcánica usa
  las del volcán y archipiélago las de playa. Con esto TODOS los
  biomas tienen refugio. Atlas en datos_extra4/5/6.js.
- Interiores con más piso, colisión en paredes/cama/cofre/fogata,
  tamaño bien distinto por nivel (104/140/178 afuera) y crafteo con
  madera o los materiales que se ven. Fuera los panales de miel
  raros (miel/néctar con 🍯).
- 64 bayas recortadas con borde duro colgando de árboles con fruta
  y en arbustos; 24 arbustos nuevos de su plantilla (fuera viejos);
  árboles/algas/corales limpios de pedacitos del vecino.
- Neblina suave (centro limpio, bordes empañados) y minimapa más
  chico centrado en ti, solo tu terreno.
- Pruebas: prueba_casas_vpm.js, prueba_interiores.js,
  prueba_arreglo_decor.js y prueba_mar.js, todo OK.
  SIN SUBIR hasta que Pepeno diga "súbelo".

## 🪨🌊 Arreglo decor/biomas + piedras sólidas + bajar al fondo del mar (2026-12-20, SIN SUBIR)
- Pepeno: objetos en otros biomas, árboles en el agua, piedras
  transparentes (el gris de la piedra es el mismo gris del fondo) y
  el mar no bajaba al fondo. Causas: el parche de hierba cruzaba de
  bioma, en puentes biomaEn devuelve tierra, sin margen de orilla, el
  retoño rebrotab a sin revisar bioma/agua, piedras y mar leían el
  atlas con celda de 160px siendo de 128px, y el fondo submarino se
  dibujaba encima de ti y de los Pokémon.
- Ahora cada objeto solo sale en su bioma y en tierra firme con margen
  según tamaño (nada en agua/puentes), el rebrote cae en el mismo
  bioma o en el tocón, y las piedras se re-recortaron de las plantillas
  de Pepeno quitando solo el fondo conectado a los bordes: sólidas,
  sin hoyos transparentes. En mar/arrecife te vas hundiendo solo
  conforme el agua se hace honda hasta el fondo con corales/algas/
  Pokémon de agua; G/🤿 emerge y te quedas en superficie hasta lo
  bajito. Foto arreglo_decor_mar.jpg (composición con assets reales).
- Pruebas: prueba_arreglo_decor.js (690 celdas, 4285 objetos, 0 malos),
  prueba_mar.js (descenso automático orilla/hondo/emerger/arrecife OK),
  node --check OK. Integrador integrar_arreglo_decor_piedras.py.
  Cambian index.html y datos_extra.js. SIN SUBIR hasta que Pepeno diga.

## ❄️✂️ Recorte nítido + selva/playa/desierto/nieve (2026-12-20, SUBIDO)
- Pepeno: "Recorta bien pq se ve borroso" + "Ya después subelo".
  Causa: WebP con pérdida, interiores a 160px cuantizados a 48 colores,
  NEAREST y canvas sin suavizar. Ahora atlas e interiores de TODOS los
  refugios nuevos en WebP LOSSLESS, interiores 320x240 LANCZOS sin
  cuantizar, exterior LANCZOS, despill sin comerse la nieve y dibujo
  con imageSmoothingQuality='high'. Foto nieve_nitida.jpg antes/después.
- datos_extra partido en datos_extra.js + datos_extra2.js +
  datos_extra3.js (<3.5 MB c/u) por el peso lossless; dividir_github.py
  ya los genera y enlaza solos. Hay que subir los 3.
- Archivo para otra IA con scripts locales:
  your_files/mundo_natural/para_otra_ia_scripts.txt.
- Pruebas CASAS-NIEVE/DESIERTO/PLAYA/SELVA/BOSQUE, REFUGIOS, AHORRO,
  CHUNKS, MENU-GUARDADO OK; node --check generado y datos_extra* OK.
  Subidos index.html, datos_extra.js, datos_extra2.js, datos_extra3.js
  y README.md. Link ?v=nieve-nitida.

## 🌲🏠 Casas del bosque (2026-12-20, SUBIDO)
- Nivel 1 sencilla pequeña, nivel 2 mediana (cuarto grande + 2
  pequeños) y nivel 3 grande amplia, en 4 tipos: raíces, madera,
  tocón y nido, recortados bien limpio sin fondo gris ni piso.
  Según especie: planta/tierra/roca raíces, fuego/lucha madera,
  volador/bicho/hada nido, demás tocón. Fuera refugios viejos de bosque.
- Materiales por tipo y nivel (ramas/hojas/lodo, troncos, seda);
  interiores de su imagen por tipo (raíces/madera/tocón/nido).
- Foto casas_bosque.jpg (composición, revisada: sin piso).
  Pruebas CASAS-BOSQUE y casas/refugios OK, node --check generados OK.
- **SUBIDO a GitHub** todo lo acumulado (Pepeno dijo «súbelo»):
  index.html + datos_extra.js + README, archivo por archivo.

## 🏰 Casa nivel 3 grande (2026-12-19, SIN SUBIR)
- Exterior nivel 3 con sprites de Pepeno (tronco con torre,
  madriguera grande, ramas con cerca, piedras grande), recortados
  bien limpio sin fondo gris ni piso pegado; pide más materiales
  que la mediana y en pradera conserva el tipo de tu especie.
- Interior amplio: cuarto grande con fogata + 2 pequeños más
  grandes (dormir con cama; cofre y comida), con pasillos.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo». Al subir,
  también datos_extra.js (atlas nivel 3). Foto casas_nivel3.jpg.

## 🏠 Casa nivel 2 mediana, 3 cuartos (2026-12-19, SIN SUBIR)
- Exterior nivel 2 con sprites de Pepeno (troncos atados,
  madriguera grande, ramas grande, piedras grande), recortados sin
  fondo gris ni piso; pide más materiales que la sencilla.
- Interior: cuarto grande con fogata + 2 pequeños (dormir; cofre
  y comida) con pasillos caminables. Nivel 1 un cuartito.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo». Al subir,
  también datos_extra.js (atlas nivel 2). Foto casas_nivel2.jpg.

## 🌱🪸🪨 Retoños, corales, mar y piedras de Pepeno (2026-12-19, SIN SUBIR)
- Retoños (1000084283_6_zwk7.jpg): 23 recortados sin fondo gris ni piso,
  uno para cada tipo de árbol (frondoso, pino, palmera, selva, nevado,
  dorado, fruta/flores). Al derribar, el retoño crece en el mismo lugar
  o en otro cercano, por etapas retoño -> joven -> adulto con fruta.
- Salvajes talan árboles para su casa: buscan árbol, lo derriban a
  golpes, cargan madera a su refugio y lo reparan/mejoran; los retoños
  repueblan. No talan borde ni casa en árbol.
- Corales (1000084286_7_iz6v.jpg): 3 bien recortados en mar/arrecife,
  bajo el agua sobre el fondo en pendiente, material coral y refugio de
  coral. Algas (5), rocas de mar (5) y corales chicos (3) también, fuera
  decor viejo equivalente bajo el agua.
- Piedras (8) y piedritas planas (8) por bioma: gris, musgo,
  nevadas/hielo; fuera rocas viejas en tierra. Empujar/excavar igual.
- Foto retonos_corales.jpg (composición). Pruebas RETONOS, ARBUSTOS,
  ARBOLES, FRUTAS, CASAS, REFUGIOS, AHORRO, CHUNKS, MENU-GUARDADO y
  PROFUNDIDAD OK; node --check OK. Ecología/agua-vuelo con fallos
  intermitentes previos (comensal, mareaNivel) no de este cambio.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo»: local un solo
  HTML + repo_git regenerados (index <3.5 MiB + 10 datos_sprites).

## 🌳 Plantilla limpia de árboles (2026-12-19, SIN SUBIR)
- Pepeno subió una plantilla más limpia (1000084278_4_y13c.jpg): 23 árboles
  recortados uno por uno por centro de tronco, sin fondo gris, sin piso
  pegado y sin halo. Es la fuente principal; reemplaza los recortes de
  las láminas anteriores y fuera árboles viejos.
- Variantes por bioma: frondoso 8, pino 4, palmera 1, selva oscura 3,
  nevado 3, dorado/otoñal 2, fruta/flores 2 (+arbustos de fruta en chico).
  Derivados solo de la plantilla para manglar/quemado/acacia/cactus/bambú.
- Fruta colgando, sacudir/derribar, colisión y balanceo igual, sin lag.
- Foto arboles_plantilla.jpg (composición, revisada: ninguno trae piso).
  Pruebas ARBOLES-LAMINAS, ARBOLES-CASAS y FRUTAS-DERRIBAR OK.
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/` regenerados
  (repo index 3,275,303 bytes, datos <3.5 MB); nada de push hasta «súbelo».

## 🌿 Arbustos de Pepeno (2026-12-19, SIN SUBIR)
- Pepeno subió plantilla de arbustos (1000084280_5_ctdv.jpg): 24 recortados
  uno por uno, sin fondo gris, sin piso ni halo. Por bioma: verde, flores
  rosas/blancas/amarillas según baya, helecho, nevado, seco/dorado, paja,
  palmera chica y espinoso. Fuera arbustos viejos.
- Decor arbusto/helecho y arbustos de bayas con la plantilla; recolectar
  igual, colisión suave, atlas ligero (~81 KB), sin lag.
- Foto: arbustos_pepeno.jpg (composición). Integrador
  integrar_arbustos_pepeno.py idempotente, vista vista_arbustos_pepeno.py.
  Pruebas ARBUSTOS-PEPENO/ARBOLES-LAMINAS/AHORRO/CHUNKS OK, node --check OK.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo»: local un solo HTML
  (39,670,383 bytes) + repo_git listo (index 3,388,187 bytes + 10
  datos_sprites_*.js <3.5 MB), con todo lo acumulado sin subir.

## ⛰️🌊🌳 Montañas con punta, hundirte bajo el mar y árbol de Pepeno (2026-12-19, SIN SUBIR)
- Cordillera Nv.8, Sierra Nv.7 y Glaciar Nv.5 con punta de nieve entre nubes, bayas de premio y mirador +40 XP.
- Todos se hunden bajo el mar con G/🤿; no acuático 1 nivel con aire que se acaba rápido. Superficie arriba, fondo en pendiente, metros y barra de aire.
- Árbol pixel-art de Pepeno recortado sin gris/halo como frondoso principal (variantes bosque/claro), fruta/sacudir/derribar igual.
- Foto montanas_mar.jpg. **Estado: SIN SUBIR**, local + repo_git regenerados.

## 🌳🏠 Árboles y casas hechas por un Pokémon (2026-12-19, SIN SUBIR)

## 🌳🍎 Cada árbol su fruta + derribar a golpes (2026-12-19, SIN SUBIR)
- Fruta por árbol, visible colgando y al sacudir: frondoso manzana/baya
  azul, tropical mango/piña, palmera coco, selva plátano, bambú brote,
  cactus tuna, acacia vaina, manglar fruta de manglar, pino piñones,
  pino nevado baya helada, anciano baya dorada, quemado carbón.
- Derribar a golpes con X: vida según tipo/tamaño (bambú 3 … anciano
  12+), se sacude, tira hojas/fruta, grietas e inclinación; al caer da
  madera, materiales y su fruta, queda tocón y retoña creciendo.
  Borde del mapa y árbol de tu casa no se derriban. Salvajes sacuden
  árboles y comen su fruta. Foto: frutas_derribar.jpg.
- Prueba prueba_frutas_derribar.js OK + árboles/casas, árboles IA y
  sacudir OK; node --check OK. **Estado: SIN SUBIR**, local + repo_git
  regenerados (index 3,303,129 bytes, datos <3.5 MB).

- Pepeno: «Mejora todos los árboles y las casas que necesites recolectar
  materiales para cada tipo y se pueda meter al interior» + «Que se vean
  más echas por un Pokémon/animal que por un humano».
- Árboles: variantes volteadas con frutos/flores, sombra más grande,
  sacudida visual al sacudir/golpear; sacudir da fruta + material
  (ramas/hojas según tipo, cactus y quemado incluidos) y golpearlos con
  el ataque da madera/ramas (pino=madera, selva=hojas, bambú=ramas,
  quemado=carbón), con descanso por árbol.
- Casas por tipo (nido, madriguera, iglú, cabaña de hojas, tipi, piedras,
  árbol, coral, telaraña, huesos): cada una pide recolectar sus
  materiales concretos; si faltan dice cuántos llevas (2/5), cuáles
  faltan y dónde salen. Construcción con % de progreso.
- Interior caminable: entrar/salir con R, botón 🏠 o F en el hueco de
  entrada; cama de hojas/paja/nieve/seda para dormir y curar, cofre,
  fogata/luz natural y rincón de comida (F junto a cada cosa). Dentro
  no molestan depredadores ni clima/desastres y se guarda la partida
  (al volver sigues adentro). Salvajes con su refugio igual que antes.
- Todo animal: nidos, madrigueras, montículos, ramas entrelazadas,
  hojas, piedras apiladas, hielo raspado, telaraña, coral y huesos;
  sin puertas, ventanas, tejas ni forma de casa humana. Interior igual.
- Integrador `integrar_arboles_casas.py` idempotente, prueba
  `prueba_arboles_casas.js`, foto `arboles_casas.jpg` (composición con
  sprites reales, no captura).
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/` regenerados;
  nada de push hasta que Pepeno diga «súbelo».

# 🌿 Mundo Natural — la vida de Bulbasaur


## 🌈 Terreno más bonito y colorido (2026-12-19, SIN SUBIR)
- Pepeno: «nesesito que se vea el terreno más bonito más colorido vaya».
- Paleta viva por bioma estilo Pokémon (pradera verde brillante, selva
  intensa, agua turquesa, arena dorada, nieve blanca azulada, volcán
  rojo/naranja, desierto cálido; también colorea el minimapa), degradado
  suave sin cuadrícula, manchas de luz/sombra sin costuras entre chunks
  y detalle por bioma: flores de colores y matitas, olitas y coral,
  ondulaciones de arena, destellos de nieve y grietas de lava.
- Todo dentro del patrón 128×128 cacheado por bioma: cero costo por
  frame, sin regresar lag ni chunks cortados; en modo ahorro se ve igual
  de colorido. Integrador `integrar_terreno_colorido.py` idempotente,
  prueba `prueba_terreno_colorido.js`, foto `terreno_colorido.jpg`
  (composición antes/después, no captura).
- Pruebas TERRENO-COLORIDO, CHUNKS, AHORRO y CARGA-TERRENO OK +
  `node --check` OK en template, local y repo_git.
- **Estado: SIN SUBIR.** Local un solo HTML (39,560,887 bytes) +
  `repo_git/` regenerados (index 3,278,691 bytes, datos <3.5 MB);
  nada de push hasta que Pepeno diga «súbelo».

## 👊 Movimientos repartidos + solo 2 puestos (2026-12-19, SIN SUBIR)
- Pepeno: «que se repartan para que se sienta el avance y solo puedas llevar 2 más puestos».
- Escalera larga: **Nv.1 Golpe** (el de antes, ni Placaje) · **Nv.4 Placaje** · **Nv.8 icónico de tu tipo** (segundo tipo Nv.15, Golpe Cuerpo Nv.24) · **Nv.12 Ataque Rápido** · demás de tus tipos por potencia en **Nv.17/23/29/36/43/50/58/66/74/82** y cada 8 niveles después · mejoras generales Nv.20/38/56. Aviso «¡X aprendió Y!» en cada desbloqueo.
- **Solo 2 movimientos puestos**: Q o 1-2 / botón táctil cambia entre tus 2; tocando el chip de ataque eliges cuáles 2 de los aprendidos llevas. Salvajes igual con 2. Guardado compatible: si traías 4 puestos quedan los 2 primeros y el resto sigue aprendido para cambiar.
- Integrador `integrar_movimientos_repartidos.py` idempotente, foto `movimientos_repartidos.jpg` (composición). Pruebas ATAQUES y MENU-GUARDADO OK antes de regenerar builds.
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/` regenerados (repo index 3,274,398 bytes, datos <3.5 MB); nada de push hasta que Pepeno diga «súbelo».


Juego de mundo abierto natural estilo Pokémon (fan game personal, sin publicar comercialmente):
naces en un entorno, sobrevives comiendo bayas, exploras 7 biomas conectados,
peleas con criaturas salvajes y subes de nivel, con narración estilo TikTok.

**Se juega en horizontal** 📱↔️ Si el móvil está en vertical, el juego avisa que lo gires
(se puede jugar así de todos modos con el botón del aviso).

## Cómo jugar
- 🔋 **Modo ahorro** (menú o pausa): para dispositivos caca; baja resolución/efectos y se activa solo si el FPS cae. Se guarda tu elección.
- Al abrir, elige dónde naces: 🌿 Selva, 🌲 Bosque, 🌸 Pradera, 🏖️ Playa,
  🌵 Desierto, ❄️ Nieve o 🌋 Volcán. Cada entorno tiene su historia, comida y peligro.
- **Teclado:** WASD/flechas mover · **X** atacar · **Q** o **1-4** cambiar ataque ⚔️ · **Espacio** saltar · **C** comer · **Z** dormir/despertar · **Enter** chat.
- **Móvil (horizontal):** joystick a la izquierda · botón **A** atacar · **⚔️** cambiar ataque · **B** comer · **S** saltar · **Z** dormir · botón 💬 chat.
- Barras: ❤️ vida (verde/amarilla/roja), 🍎 hambre (baja con el tiempo; si llega a 0 pierdes vida)
  y barra azul de experiencia. Come bayas 🫐 de los arbustos con B/C junto a ellos.
- Dormir recupera vida pero el hambre sigue bajando. Si te desmayas, despiertas donde naciste.
- Hay ciclo día/noche, minimapa con los biomas y nombre del entorno al entrar.

## Archivos
- `index.html` — TODO el juego en un solo archivo (~26 MB): los 988
  Pokémon van embebidos dentro y solo se decodifican cuando aparecen
  cerca. No necesitas ninguna carpeta para jugar ni publicar.
- El código fuente editable está en `~/workspace/mundo_natural/` (`template.html` + `build.py`).

## Añadir más personajes
Mándame el zip PMD del Pokémon (como el de Bulbasaur) y yo lo meto: se agrega una entrada
en el objeto `PERSONAJES` del código con sus hojas Idle/Walk/Attack/Hurt/Eat/Sleep
(8 direcciones) y queda elegible. Lo mismo para entornos nuevos: se agregan en `ENTORNOS`
y en la función `biomaEn`.

## Publicar gratis
**GitHub Pages:** crea cuenta en github.com → repositorio nuevo (p. ej. `mundo-natural`) →
sube `index.html` → Settings → Pages → rama `main`. Tu juego queda en
`tunombre.github.io/mundo-natural`.

**itch.io (más fácil desde el móvil):** crea cuenta → "Upload new project" → tipo HTML →
sube el `index.html` (o un zip con él) → marca "This file will be played in the browser".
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
- **Todo dentro del HTML:** las 988 hojas, los datos de especies y las
  miniaturas van embebidos en base64 dentro de `index.html`. Cada hoja
  solo se decodifica a imagen cuando ese Pokémon aparece cerca o
  naces como él (caché de 40, libera las más viejas/lejanas). La carpeta
  `sprites_juego/` queda como fuente para regenerar, pero el juego ya
  no depende de ella.
- **Publicar = subir solo `index.html`** (GitHub Pages o itch.io, un solo
  archivo). Pesa ~26 MB (unos 20 MB con la compresión gzip de GitHub
  Pages); la hoja típica pesa ~19 KB. No se redujo la calidad: las hojas
  ya son WebP sin pérdida muy eficientes, recodificarlas con pérdida las
  hacía más grandes y bajarles la resolución a la mitad les quitaba la
  mitad de los píxeles originales.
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

- **No eliges Pokémon: naces al azar** 🎲 en la forma inicial de una
  línea evolutiva de tu entorno, sin legendarios ni míticos. En la
  revelación se ve la línea completa, p. ej. «Bulbasaur → Ivysaur (Nv.16) →
  Venusaur (Nv.32)». Los Pokémon sin evolución también pueden tocarte.
- Líneas posibles por entorno: selva 14, bosque 95, pradera 102, playa 56,
  desierto 9, nieve 79, volcán 23.
- Evolucionas al llegar al nivel de tu línea (datos PokéAPI: primera
  evolución ~Nv.16-20, segunda ~Nv.32-40). Piedra/intercambio/amistad se
  simplifican a nivel + condición visible: de noche/día, cerca del agua,
  en cueva, bien alimentado, amistad (come y duerme bien), montaña/nieve,
  volcán, bosque/selva, playa/mar o desierto. Eevee tiene sus 8 ramas y
  **tú eliges** en qué convertirte según dónde y cuándo estés.
- La evolución tiene secuencia con brillo y narración, no ocurre en mitad
  de una pelea (se encola hasta estar tranquilo), conserva nivel/XP y
  vida/hambre proporcionales, sube tu vida máxima y se sincroniza en
  multijugador. Comer también da un poco de XP.
- Los salvajes aparecen sobre todo en forma base; las intermedias son
  menos comunes y las finales raras y fuertes (más en montaña/cueva).
  Algunos evolucionan ante tus ojos si sobreviven y comen, y las manadas
  mezclan crías base con un adulto ya evolucionado cuidándolas.
- Si una evolución no tiene sprite en PMDCollab, se salta a la siguiente
  con sprite (Pikipek → Toucannon) o la línea se detiene ahí (Pansear).
  Mega/gigamax no son evolución normal.
- Datos: `pokedex_biomas/evolucion.json` generado por
  `pokedex_biomas/build_evolucion.py` desde PokéAPI
  (`fuentes/pokemon_species.csv` + `pokemon_evolution.csv`).

## 🌱 Pasto estilo Esmeralda con degradado por ambiente

Terreno de pasto recreado por código como la referencia de Pepeno (sin
pegar la imagen): base clara, matitas oscuras tipo «w» en patrón
desfasado y puntitos sutiles, en patrones de 128×128 pre-renderizados
por ambiente (cacheados, sin costuras en el mapa gigante y sin costar
por frame). El color cambia para dar ambiente: pradera verde claro
vivo como la foto, bosque más profundo, selva oscura saturada, playa
con matas amarillentas, desierto con matas secas, nieve escarchada y
volcán con pasto quemado/oliva y grietas. Entre biomas hay degradado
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

## 🏊 Natación (2026-12-17, lista en local, SIN subir a GitHub)

- **Quién nada (según Pokédex/tipo, campo `nada` en los datos):**
  217 de 988 especies. Nivel 2 (168, nadadores fuertes): todo tipo
  agua —incluidos duales agua/fuego, agua/roca, agua/tierra— más
  curados como Dratini/Dragonite, Lugia, Latias/Latios, Eelektross,
  fósiles marinos, Stunfisk, Dhelmise, Croagunk/Toxicroak, Eiscue y
  Cetitan. Nivel 1 (49, saben nadar): anfibios y aves acuáticas
  (Azurill, Turtwig y familia, Carnivine, Masquerain, Ursaluna,
  Clodsire, Grimer, Sandygast/Palossand, Farfetch'd, Wattrel,
  Delibird, Beartic, Avalugg, Goomy y familia, serpientes, Bidoof,
  Eevee, Pikachu/Raichu, osos, mustélidos, Baxcalibur, Surskit…).
  El resto (771) es terrestre: no entra a agua profunda, solo a la
  orilla a beber; fuego/roca/tierra sin agua la evitan con narración
  propia. La revelación de nacimiento dice si tu Pokémon nada.
- **Animación:** hojas reconstruidas a resolución completa con bloque
  `swim` solo para nadadores: 41 con Float real de PMD y 176 con
  respaldo Walk/Idle semisumergido (cuerpo hundido y recortado bajo
  la superficie), ondas/estela elípticas y sombra azul bajo el agua.
  En tierra el acuático fuerte es torpe (×0.55 salvaje, ×0.72
  jugador); en el agua es rápido (×1.3), el ocasional ×0.92-0.95.
- **Jugador:** si tu especie nada, entras a río/lagos y exploras el
  mar hasta la corriente (y≈15980, narración); si no, puentes como
  antes y el salto no cruza agua profunda. Nadando puedes atacar,
  saltar fuera del agua con chapoteo 💦, dormir flotando y, si tu
  dieta es peces, pescar con B/C. Si evolucionas en el agua a una
  especie que no nada, chapoteas hasta la orilla.
- **Ecología:** los pools de río/mar solo traen nadadores. Los
  acuáticos viven en agua abierta, cazan peces en el agua y pueden
  amenazar presas que beben en la orilla; el depredador terrestre no
  caza en agua profunda. El anfibio (nivel 1) sale a la orilla a
  dormir; el fuerte duerme flotando. Un terrestre que cae al agua
  chapotea 💦 hasta la orilla con narración documental.
- **Multijugador:** la animación `swim` se sincroniza (servidor local
  actualizado en `servidor/server.js`, sin desplegar); los remotos se
  dibujan nadando con estela.
- **Verificación:** `prueba_nadando.js` (acuático cruza el río con
  animación swim, terrestre no entra, fuego evita y chapotea fuera,
  jugador acuático entra/cruza/sale, pools río/mar solo nadadores,
  caza acuática) + `node --check` del script del template y del
  servidor. Foto: `vista_nadando.jpg` (composición con sprites
  reales: Lapras/Squirtle/Magikarp nadando, Bulbasaur en la orilla,
  Charmander lejos del agua).
- **Estado:** regenerados el HTML local de un solo archivo y
  `repo_git/` (index + 10 `datos_sprites_*.js`, todos <3.5 MB),
  **sin push**: queda listo para cuando Pepeno diga «súbelo».

## Mapa más grande + red de agua (2026-12-17, SIN SUBIR a GitHub)
- **Mapa 32400×24300** (antes 21600×16200): 1.5× por lado, 2.25× área.
  Toda la geografía (biomas, río, caminos, puentes, mesetas, cordilleras,
  cuevas, spawns, subzonas) escalada 1.5× de forma consistente; velocidades
  y tamaños de sprite sin escalar. Generación por celdas + culling igual:
  los objetos activos en vista 1280×720 no crecieron (63–159 decor según
  zona, límite de prueba 280).
- **Agua: 10.3% → 19.4% de la superficie** (muestreo rejilla 60px;
  dulce 5.40%, mar 12.19%, pantano 0.66%, helada 0.45%, oasis 0.69%).
  Zonas como datos (`ZONAS_AGUA` elipses + `RIOS` polilíneas con ancho,
  tipo dulce/mar/pantano/helada/oasis en `tipoAguaEn`).
- **Red de afluentes (11):** Río de la Selva (lago selva → río principal,
  puente donde lo cruza el camino selva-pradera), Arroyo de la Cascada
  (Laguna de la Montaña → río, con cascada), Arroyo Helado (Lago Helado →
  río, con cascada), Río Cristalino (Lago Cristalino → río), Arroyo del
  Pantano (Pantano → Lago de la Selva), Arroyo del Humedal, Arroyo del
  Manantial (Manantial de la Cordillera → Lago Cristalino), Arroyo de la
  Laguna + Desagüe del Lago del Bosque, Arroyo de la Pradera (lago este →
  mar, puente en la costa) y Arroyo del Oasis (Oasis Dorado → mar, puente
  en la costa sureste). Río principal con 7 puentes (nuevos en y=15350
  camino pradera-desierto y y=21100 costa); 10 puentes en total.
- **Zonas nuevas:** Pantano de la Selva (nenúfares, juncos, orilla fangosa
  lenta) + Humedal de la Pradera, Lago Helado (hielo transitable en el
  borde, agua en el centro), Laguna de la Montaña, Manantial de la
  Cordillera, Lago del Bosque, Laguna de la Selva, Lago de la Pradera
  Este, Laguna de la Pradera, Oasis de las Palmeras (el Oasis Dorado de
  siempre ahora es tipo oasis, con palmeras en la orilla), bahías
  (Costa, Desierto, Amanecer al este, Volcán), mar del sur más grande
  (costa ~y=22200 con bahías) y franja de mar al este (costa ~x=31500).
  Corriente límite: y>23970 o x>32100. Orillas con arena degradada y
  espuma como antes.
- **Vida por tipo de agua** (`idsPoolAgua`, reglas sobre datos reales
  tipo/bioma/nada/tamaño + ejemplos curados cortos; solo nadadores):
  dulce 113 especies (Magikarp, Goldeen, Poliwag, Psyduck, Lotad…),
  mar 69 (Tentacool, Wailmer, Wingull, Shellder…), pantano 26 (Lotad,
  Surskit, Wooper, Croagunk, Barboach, Tympole, Palpitoad), helada 19
  (Seel, Spheal, Piplup, Dewgong, Walrein…), oasis 66 chicas de
  río/playa (Marill, Wooper, Lotad, Psyduck…) y en la orilla del oasis
  se juntan los del desierto a beber. Manadas de peces (Magikarp,
  Goldeen, Tentacool, Wingull…), depredadores acuáticos cazando en el
  agua, comida peces/algas en el agua (jugador con dieta plantas también
  come algas nadando). Nacer en la playa: pool con mar y peso ×3.2 para
  nadadores fuertes. Terrestres cruzan por puentes; nadadores recorren
  la red nadando.
- **Verificación:** `prueba_mapa_agua.js` nueva (BFS terrestre rejilla
  60px desde cada spawn: 93.6% de la tierra alcanzable y llegada sin
  nadar a los 7 spawns, 8 cuevas, 2 picos y 10 puentes; BFS nadador
  desde el pantano: 41051 celdas conectadas hasta lagos, río, mar del
  sur, Oasis Dorado y Bahía del Amanecer; caminos nunca cruzan agua sin
  puente; pools solo nadadores con curados presentes y frecuentes).
  Actualizadas `prueba_mapa_grande.js`, `prueba_nadando.js` (pools de
  los 5 tipos), `prueba_pools.js`, `prueba_pasto.js`,
  `prueba_ecologia.js` (stubs que faltaban). Todas las pruebas pasan +
  `node --check` del script extraído y del servidor (límites
  32400×24300). De paso se arregló que quien chapotea se quedaba a unos
  px de la orilla sin salir.
- **Fotos:** `vista_agua.jpg` (1280×720, Pantano de la Selva con
  Ludicolo/Seismitoad/Toxicroak/Quagsire/Lotad/Wooper nadando entre
  nenúfares y juncos, Bulbasaur en la orilla fangosa; composición con
  sprites reales) y `minimapa_completo.jpg` (1296×972, compuesto desde
  la geografía real muestreada cada 25px).
- **Estado:** regenerados el HTML local de un solo archivo y `repo_git/`
  (index + 10 `datos_sprites_*.js`, cada uno <3.5 MB, mismo número de
  archivos), **SIN SUBIR**: nada de push a GitHub, queda listo para
  cuando Pepeno diga «súbelo».

## 🏔️ Montañas colosales (2026-12-17, SIN SUBIR a GitHub)
- **Cordillera Colosal** (noreste): 6 pisos de altura hasta una cima entre
  nubes y niebla; **Sierra Colosal del Bosque**: 5 pisos; cono del volcán
  con cráter nivel 3. Caras de acantilado mucho más altas con estratos,
  nieve progresiva por piso (roca → escarcha → nieve → cima blanca) y
  silueta grande que se ve desde lejos.
- **Senderos en zigzag** largos de subida a cada cima, **2 puentes
  colgantes** entre picos (Sierra y Puente de las Nubes, con balanceo),
  cascadas nuevas en ambas cordilleras y bayas de premio en las cimas.
- **Vida de altura:** contexto `cima` desde el piso 4: dominan tipo
  roca/hielo/volador/tierra (cabras, águilas…), finales más frecuentes.
  Arriba pega el **viento y el frío**: narración al llegar al piso 4,
  hambre baja más rápido según altura y mirador con +25 XP en la cima.
- Colisión por altura intacta (pared bloquea, rampas/caminos suben);
  minimapa con picos grandes según nivel. Verificado con
  `prueba_montanas.js` (BFS: 94.2% tierra alcanzable sin nadar, cimas,
  cuevas, puentes y spawns alcanzables; nadador pantano→mar conectado)
  y el resto de pruebas en verde. Fotos: `vista_montana_base.jpg` y
  `vista_montana_cima.jpg` (composiciones con sprites reales).
- **Estado: SIN SUBIR.** Solo cambió `repo_git/index.html` (los 10
  `datos_sprites_*.js` quedaron idénticos byte a byte); se publicará
  junto con natación y mapa de agua cuando Pepeno diga «súbelo».

## 🧗 Escalada tierra/roca (2026-12-17)
- Interpretación: Pepeno escribió «escanear», casi seguro **escalar**
  (venía de pedir montañas colosales). **133 especies** de tipo tierra
  (y roca como pariente natural) trepan caras de acantilado directamente,
  sin sendero: jugador se pega a la pared y sube/baja con joystick o
  flechas, a ~45% de velocidad, con temblor de esfuerzo, polvo y
  piedritas cayendo, sombra en la pared y hambre ×1.9 escalando.
  Narración +4 XP la primera vez. No escalan cascadas ni paredes desde
  agua profunda; bajar no hace daño.
- Salvajes tierra/roca también escalan (atajos entre pisos, refugio):
  si una presa escaladora cambia de piso y su cazador no escala, la
  cacería se pierde con narración. La revelación de nacimiento dice si
  tu Pokémon escala.
- Verificado con `prueba_escalada.js` (ESCALADA OK: Sandshrew/Geodude/
  Onix sí, Bulbasaur no; pared real bloquea sin escalar y se trepa
  escalando; BFS escalador llega a ambas cimas sin sendero) y
  `node --check`. GIF: `escalando_montana.gif` (Sandshrew y Geodude
  trepando, composición con frames reales).
- **Estado:** local un solo HTML + `repo_git/` listos; solo cambiaron
  `repo_git/index.html` y `repo_git/README.md` (datos idénticos).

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
- Pepeno: «Que sea cuevas extendida por todos el mapa ocultas bajo
  tierra también andar más tipos de comida».
- **Red subterránea**: 34 bocas (14 visibles + 20 ocultas) unidas por
  galerías con curvas en las mismas coordenadas del mundo (8.7% de la
  superficie); 6 cámaras (Cristales, Lago Oscuro, Río Oscuro, Helada,
  Caverna Profunda y Magma nivel 3 con tesoro). Río/lago oscuro
  nadables, salidas ocultas excavables desde arriba o abajo, minimapa
  subterráneo, vida por profundidad, zona multijugador `subterraneo`
  (servidor actualizado, sin desplegar). Decor/comida por celdas
  deterministas alrededor del jugador (culling).
- **26 comidas** por dieta/bioma con nodos en cada ambiente, bayas de
  colores con efectos, inventario con iconos, guardar si estás lleno,
  dieta Pokédex aprovecha mejor, salvajes buscan su comida específica.
- Verificado: `prueba_subterraneo_comida.js` OK (BFS 34 bocas + 6
  cámaras), cuevas/excavar, ecología, mapa grande, multijugador y resto
  en verde; `node --check` del juego y servidor. Ecología es aleatoria:
  falló 1 de 6 corridas sin relación (5/5 después).
- **Estado: SIN SUBIR.** Solo cambiaron `repo_git/index.html` y
  `repo_git/README.md`; los 10 `datos_sprites_*.js` idénticos (md5).

## 💢 Más agresividad (2026-12-17)
- Pepeno: «Añade más agresividad a algunos Pokémon».
- **Niveles por especie**: 611 tranquilos, 192 territoriales, 158
  agresivos y 27 muy agresivos (Primeape, Gyarados, Sharpedo, Tyranitar,
  Garchomp, Hydreigon, Krookodile, Pangoro, Fearow…), por curados +
  reglas de comportamiento/dieta/tipo/tamaño. La mayoría sigue tranquila.
- Territorio marcado con círculo punteado rojo y arañazos; si invades,
  te acercas a su cría o a su comida: aviso gruñendo con 💢 y luego
  persecución con embestidas. Ataque en grupo (Beedrill, Spearow,
  Mankey/Primeape, Carvanha/Sharpedo nacen en grupo y se suman).
  Nocturnos más bravos de noche. Si los atacas, los agresivos
  contraatacan en vez de huir. Dan más XP (+35% por nivel) y pegan más.
- Huir funciona: salir del territorio, esconderse en madriguera/cueva,
  nadar o escalar donde no llegan los calma y vuelven a su zona.
- Verificado: `prueba_agresividad.js` AGRESIVIDAD OK (Primeape persigue,
  Bulbasaur no, huida y madriguera calman, Beedrill en grupo) y resto de
  pruebas en verde; `node --check` del juego y los 10 datos. GIF:
  `pokemon_agresivo.gif` (composición con frames reales).
- **Estado: SIN SUBIR.** Solo cambiaron `repo_git/index.html` y
  `repo_git/README.md`; los 10 `datos_sprites_*.js` idénticos (md5).

## ⚔️ Ataques, debilidades/resistencias y estadísticas (2026-12-17, SIN SUBIR)
- **103 ataques** con nombre en español, tipo, categoría
  físico/especial/estado, potencia, precisión, enfriamiento propio y
  efecto (quemadura, veneno, parálisis, ralentiza, dormir/congelar,
  cura al drenar y mejoras Danza Espada/Maquinación/Agilidad/
  Fortaleza/Acua Aro/Danza Dragón). Se aprenden por tipo y nivel:
  naces con Placaje, Ataque Rápido y el ataque icónico de tu tipo
  (Charmander: Ascuas; Bulbasaur: Látigo Cepa + Picotazo Veneno), y
  desbloqueas mejores a Nv.7/14/22/32/44/58/74. Máximo **4 equipados**
  (Placaje + los mejores con daño + 1 mejora); **Q** o **1-4** cambian
  de ataque, botón **⚔️** en móvil, y el chip del HUD muestra el ataque
  listo con su tipo (color) y potencia. Alcance según el ataque: corto
  frontal, disparo/rayo largo o alrededor golpeando a varios.
- **Debilidades y resistencias clásicas** (×2/×0.5/×0; con dos tipos se
  multiplican: hielo ×4 contra planta/volador, planta ×0.25 contra
  fuego/volador, eléctrico no afecta a tierra). Narración «¡Es muy
  eficaz!» / «No es muy eficaz...» / «No le afecta…», icono del tipo y
  número de daño flotante.
- **Estadísticas base reales** (PokéAPI) de las **988 especies**:
  PS/Atq/Def/AtqEsp/DefEsp/Vel visibles en la revelación de nacimiento,
  en el HUD y al subir de nivel/evolucionar. El daño usa la fórmula de
  los juegos adaptada (nivel, potencia, Atq/Def o AtqEsp/DefEsp, STAB
  ×1.5, efectividad, tamaño suave): Charmander Nv.5 con Ascuas pega 17
  a Bulbasaur contra 5 de Placaje. Tu vida máxima sale de tu PS base +
  nivel (Snorlax aguanta mucho más que Charmander) sin romper
  hambre/curación.
- **Los salvajes también pelean con sus ataques** y tienen nivel según
  etapa/rareza/zona (profundo y cima, más nivel; se ve junto a su
  nombre): agresivos y depredadores eligen el ataque con ventaja de
  tipo contra ti o contra su presa (la caza con ventaja es más rápida
  y la presa resistente aguanta más), los tranquilos usan Placaje.
  Efectos de estado con icono sobre la cabeza para ti y para ellos;
  quemadura/veneno dañan por tiempo (a los salvajes los dejan débiles,
  sin gore) y Acua Aro cura poco a poco. Ecología, manadas, simbiosis
  y multijugador intactos (la animación de ataque ya se sincronizaba).
- **Créditos y licencia:** catálogo de ataques y tabla de tipos
  adaptados de **PokéSurvivor de JPTER78**
  (https://github.com/JPTER78/pokesurvivor), licencia **PolyForm
  Noncommercial 1.0.0** (uso no comercial con atribución; la tabla aquí
  es la clásica ×2/×0.5/×0, sin el suavizado del original).
  Required Notice: Copyright 2026 JPTER78 (https://github.com/JPTER78/pokesurvivor)
  Estadísticas base: PokéAPI. El aviso también va en la pantalla de
  inicio y en la revelación de nacimiento del juego.
- Verificado con `prueba_ataques.js` (ATAQUES OK: 103 ataques, 988
  especies con stats y ataque, fuego ×2, eléctrico ×0, duales ×4/×0.25,
  STAB, AtqEsp/DefEsp cambian el daño, desbloqueo por nivel, efectos y
  elección con ventaja) y el resto de pruebas en verde (ecología es
  aleatoria y falla a veces igual que antes de este cambio: la caza/
  comensal dependen del hambre al nacer). `node --check` del template,
  del HTML local, del `repo_git/index.html` y de los 10 datos.
  Foto: `vista_ataques.jpg` (Charmander Ascuas contra Bulbasaur,
  composición con sprites reales).
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/` regenerados y
  listos; solo cambiaron `repo_git/index.html` y este README (los 10
  `datos_sprites_*.js` idénticos byte a byte, md5). Se publica cuando
  Pepeno diga «súbelo», junto con cuevas/subterráneo/agresividad.

## 🌦️ Terreno rico, climas y desastres naturales (SIN SUBIR)
- **Terreno más rico por bioma**: racimos de flores, helechos, rocas con
  musgo, hongos decorativos, charcos con ondas cuando llueve, dunas con
  sombra, huesos en el desierto, conchas en la playa, **grietas de lava
  con brillo que queman si te paras encima** (los de fuego no), ceniza,
  huellas y cristales de hielo en la nieve, brillos/reflejos del sol y la
  luna en el agua, burbujas de lodo en el pantano y grietas en el hielo.
  Sombras de nubes paseando, hojas/polen de día, luciérnagas de noche,
  ceniza en el volcán y nieve en altura. Todo por celdas con culling:
  el rendimiento móvil no cambia.
- **9 climas por bioma, hora y altura** (cambian cada 1-2 min, chip en
  el HUD y en el reloj): sol, nublado, lluvia, tormenta con rayos,
  niebla, nevada, tormenta de arena, calor extremo y viento fuerte.
  En la selva llueve seguido, en el desierto manda el calor/arena, en
  la cima nieve/viento y el pantano de noche se llena de niebla.
- **Efectos jugables**: lluvia potencia agua ×1.5 y apaga fuego ×0.5
  (y cura quemaduras; los de planta se reviven), sol potencia fuego y
  planta, tormenta potencia eléctrico pero los rayos son peligrosos
  nadando o en la cima, arena daña a quien no sea tierra/roca/acero,
  calor da hambre extra y castiga al hielo, nieve ralentiza salvo a
  los de hielo, niebla reduce la visión, viento empuja (y acelera a
  los voladores). Los salvajes reaccionan: se refugian/duermen con
  tormenta/arena/nevada, los de agua/planta salen a jugar bajo la
  lluvia y los de hielo se esconden del calor.
- **7 desastres naturales ocasionales con aviso documental** (círculo
  de peligro en el suelo, ~12 s para refugiarse, sin gore): terremoto
  (tiembla la pantalla, caen piedras y la grieta **abre una boca
  oculta** de la red subterránea), erupción (ceniza y ríos de lava
  temporales), inundación (sube el agua; acuáticos felices, terrestres
  a zonas altas), sequía larga (menos comida/hambre extra), huracán
  en la costa (olas y viento que empuja), avalancha en la cordillera
  e incendio forestal que **la lluvia apaga**. Refugio según desastre:
  cueva/madriguera siempre, agua para incendio/erupción/sequía, altura
  para inundación, volar para terremoto. Al terminar, el terreno se
  recupera, crece comida nueva y ganas +10 XP si lo viviste.
- Verificado con `prueba_clima_desastres.js` (CLIMA-DESASTRES OK:
  distribución de climas por bioma/hora/altura, factores de ataque con
  daño real Ascuas sol 29 vs lluvia 11, daño/velocidad/visión por
  clima, desastres por bioma, refugios y decor de terreno) y el resto
  de pruebas en verde (ecología/nadando aleatorias fallan a veces como
  antes de este cambio). `node --check` del template, HTML local,
  `repo_git/index.html` y los 10 datos. GIF: `vista_clima.gif`
  (tormenta con rayo, Squirtle feliz y Charmander refugiado,
  composición con sprites reales).
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/` regenerados;
  solo cambiaron `repo_git/index.html` y este README (los 10
  `datos_sprites_*.js` idénticos byte a byte, md5). Se publica cuando
  Pepeno diga «súbelo», junto con lo acumulado sin subir.

## 🏠🎒 Refugios construibles e inventario — SIN SUBIR
- **Materiales por bioma** (10): ramas, hojas grandes, piedras, lodo,
  seda, bloques de hielo, huesos, conchas, troncos y coral. Nodos en
  cada bioma (selva hoja/seda, nieve hielo, mar coral/concha, desierto
  hueso…): se recogen **caminando encima** o atacándolos, y vuelven a
  crecer. El aviso dice cuánto te falta para tu refugio.
- **Refugio según especie/bioma** (10): nido de ramas, madriguera
  reforzada (tierra/roca), iglú (nieve/hielo), cabaña de hojas
  (selva/playa), tipi de troncos (bosque), refugio de piedras
  (montaña/volcán), nido en el árbol (voladores), refugio de coral
  (acuáticos nadando), telaraña (bichos) y refugio de huesos
  (desierto). Construir con **R** o botón 🏠: tarda unos segundos con
  barra de progreso y partículas; alejarse cancela y devuelve
  materiales. Queda en el mundo y en el minimapa.
- **Es tu hogar**: dormir ahí con Z cura más que cueva/madriguera y
  protege de clima y desastres; **cofre** para guardar/sacar comida y
  materiales (22/32/42 según nivel); **mejora a nivel 2-3** (más
  defensa, cofre y cura) y **reparación** tras un desastre (el
  desastre golpea el refugio si está en su zona). Si te desmayas
  cerca, despiertas en casa.
- **Inventario completo con I** o botón 🎒 (horizontal): comida,
  materiales y objetos especiales (pluma de voladores = velocidad,
  escama de acuáticos = XP) con iconos y cantidades; comer/usar,
  guardar en cofre y soltar al suelo. **Capacidad según tamaño y
  fuerza** (Joltik 22, Bulbasaur 26, Onix 35, Wailord 41). HUD con
  🎒 total/capacidad y nivel de refugio.
- **Salvajes con inventario y refugio**: ~45% carga comida o un
  material (se ve el iconito al llevarlo a casa), ~30% tiene su
  refugio junto a su territorio con cofre y lo defiende; lleva su
  carga a sus crías, la suelta si huye o pierde, y los comensales
  (Murkrow, Meowth, Nickit…) te pueden **robar una comida** de la
  mochila. Multijugador: refugios locales por jugador (sin tocar el
  servidor).
- Verificado con `prueba_refugios.js` (REFUGIOS-INVENTARIO OK:
  recolectar→construir→dormir→cofre→mejorar→reparar, capacidad por
  especie, refugio por tipo/bioma) y el resto de pruebas en verde
  (ecología/nadando aleatorias como antes). GIF `vista_refugio.gif`
  + foto `vista_refugio.jpg` (cabaña + inventario/cofre, composición
  con sprites reales).
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/` regenerados;
  solo cambiaron `repo_git/index.html` y README (los 10
  `datos_sprites_*.js` idénticos byte a byte, md5). Se publica cuando
  Pepeno diga «súbelo», junto con lo acumulado sin subir.

## 🎬 Eventos documentales por bioma (SIN SUBIR)
- Como el video de Los Archivos del Profesor Oak que subió Pepeno
  (Aron sobreviviendo en la cueva, Sableye y su tesoro de gemas,
  Garchomp peleando por él, Tyranitar vs Aggron/Steelix, evolución
  dramática tras sobrevivir), pero **en todos los biomas pasan cosas
  interesantes**: **48 eventos, 4 por bioma** (selva, bosque,
  pradera, playa, desierto, nieve, volcán, montaña, río, mar,
  pantano y subterráneo).
- Cada evento tiene **fases** (aviso → acción → desenlace, ~33 s),
  protagonistas con nombre e iconos 💢/❤️/👀/❗, **narración
  documental** específica al inicio, en la acción y al final, y
  círculo de escenario con título. Tipos de guion: duelo de
  gigantes, caza, tesoro disputado, robo, rescate de cría, manada/
  migración, nacimiento, refugio contra el clima, fiesta y
  **evolución ante tus ojos** (Aron→Lairon, Larvitar→Pupitar,
  Numel→Camerupt). Sin gore: nadie muere en el guion.
- El jugador puede **mirar** (XP por presenciar el desenlace),
  **huir** (si te alejas mucho se cancela), **ayudar** atacando al
  antagonista o poniéndose junto a la cría (más XP + botín de
  comida/material/objeto) o **robar el tesoro** parándose encima
  (gemas, miel, perla, hongo dorado…).
- **Frecuencia balanceada**: primer evento a los ~45 s y luego uno
  cada 2.5-4.5 min cerca de ti, en tu bioma actual, sin saturar.
  Indicador ✨ pulsante en el borde de pantalla y estrella en el
  minimapa (también bajo tierra).
- Respeta lo ya hecho: los protagonistas no rompen la ecología
  (agresividad/caza no pisan el guion y al terminar vuelven a su
  vida), convive con clima/desastres/refugios/ataques.
- Verificado con `prueba_eventos_doc.js` (EVENTOS-DOC OK: 12
  biomas × 4 eventos, los 48 completan fases con narración y
  recompensa, ayudar/robar > mirar, Aron evoluciona a Lairon,
  frecuencia sin saturar) y el resto de pruebas (ecología aleatoria
  falla algunas corridas igual que antes de este cambio). GIF
  `vista_evento_doc.gif` + foto `vista_evento_doc.jpg` (tesoro de
  Sableye, composición con sprites reales).
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/`
  regenerados. Se publica cuando Pepeno diga «súbelo», junto con lo
  acumulado sin subir.

## ✨ Sprites de ataques del fangame + revisión de virus (SIN SUBIR)
- Pepeno pidió sacar los sprites de ataques que faltaran de
  PokéSurvivor y revisar si el zip tiene virus. **El zip no trae PNG
  de efectos**: trae **23 formas pixel-art generadas por código**
  (`js/entities/vfx.js`: llama, gota, burbuja, hoja, rayo, fragmento,
  roca, masa, aguja, estrella, estela, viento, telaraña, anillo,
  media luna, nota, impacto, garra, mandíbulas, flecha, bola, sombra
  y corazón), **paletas por tipo** y qué forma usa cada movimiento.
  Se adaptaron a Mundo Natural: los **103 ataques** tienen sprite
  propio (Ascuas=llama, Pistola Agua=gota, Impactrueno=rayo,
  Látigo Cepa=hojas, Rayo Hielo=fragmento con rayo, Rayo=zigzag
  eléctrico…), con proyectil/estela, rayo, golpe, aura, nova, cono,
  meteoros, minas, remolino, terremoto y mejora según el
  comportamiento, para jugador, salvajes (caza/rivalidad/defensa/
  ataque a ti) y duelos documentales. Dibujo sin suavizado, píxel
  nítido. Maquinación era el único sin forma en el original: flecha
  psíquica. Script: `integrar_sprites_ataques.py` (solo lee el zip,
  no ejecuta nada de adentro). Licencia PolyForm Noncommercial con
  atribución a JPTER78, como ya estaba en créditos.
- **Revisión de virus (estática, sin ejecutar nada del zip):** 15,640
  entradas; 13,476 PNG de Pokémon (todos con cabecera PNG válida),
  código JS/HTML/CSS, fuentes y documentos. **Ningún ejecutable**
  (.exe/.dll/.bat/.ps1/.msi/.jar/.apk…), ninguna firma MZ/ELF/Mach-O
  ni zip incrustado, sin rutas tramposas ni enlaces simbólicos. El
  único `.sh` es una herramienta del autor para publicar su dominio
  (compila y hace commit, sin descargas). Sin `eval`/`atob`/base64
  largo en el juego (solo en una herramienta de tráiler y tests), sin
  mineros de cripto, sin WebSockets ocultos. Sí se conecta a
  servicios normales de un juego web si se juega en su sitio:
  Firebase (cuentas/ranking/coop), su dominio pokesurvivor.com,
  YouTube para saber si hay directo y WebRTC para cooperativo. No
  hay ClamAV instalado aquí, así que fue revisión manual estática:
  **no se encontró nada malicioso, pero eso no es garantía
  absoluta**; como con cualquier fangame, mejor jugarlo en su web
  oficial y no ejecutar scripts de herramientas si no hace falta.
- Verificado con `prueba_sprites_ataques.js` (SPRITES-ATAQUES OK:
  23 formas, 19 paletas, 103 ataques con visual, cada
  comportamiento crea efectos y expiran, Ascuas vuela al objetivo)
  y el resto de pruebas. GIF `sprites_ataques.gif` + foto
  `sprites_ataques.jpg` (Ascuas, Pistola Agua, Impactrueno, Látigo
  Cepa y Rayo Hielo; composición con sprites reales).
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/`
  regenerados; solo cambian `repo_git/index.html` y README (los 10
  `datos_sprites_*.js` idénticos). Se publica cuando Pepeno diga
  «súbelo», junto con lo acumulado sin subir.

## 🌄 Terreno estilo Pokémon Reloaded/GBA (SIN SUBIR)
- Pepeno pidió sacar el terreno gráfico de Pokémon Reloaded Android.
  Se bajó el APK oficial (github.com/Klisee/pokemon-reloaded-android,
  release v1.1.0, arm64-v8a, 40 MB) y se inspeccionó **solo como
  datos** (sin instalar ni ejecutar nada): 316 entradas; los assets
  son controles táctiles, shaders (`mods/*.ini`), fuentes, licencias
  y un soundfont, y el motor es `libgm8emulator.so`. **El APK es solo
  el cliente emulador: no trae el juego ni tiles/terreno**, así que
  no había terreno que extraer.
- Por eso el terreno se **recreó por código** con estética
  Reloaded/GBA (pixel-art de bloques de 2px, misma resolución de
  tile 32px, paleta por ambiente, bordes escalonados), sin afirmar
  que salió del APK. Crédito en el juego: inspiración Pokémon
  Reloaded (fangame de F3R; cliente Android de Klisee), sin assets
  del APK. Scripts: `integrar_terreno_reloaded.py` +
  `integrar_terreno_reloaded2.py`.
- **Biomas/superficies cubiertos, todo con patrones cacheados
  128×128** (canvas offscreen, se crea una vez): selva (hojas
  grandes, sombra densa, flor exótica), bosque (agujas, piñas,
  sombra de copa), pradera (florecitas pixel, hierba alta en
  manchones), playa (ondas de arena, conchas), desierto (dunas,
  grietas secas, piedritas), nieve (cristales, montículos,
  huellas), volcán (basalto, ceniza, grietas con brasa), mar y río
  (olas en chevrón animadas en 2 cuadros, espuma), pantano (lodo,
  nenúfares, juncos, burbujas), lago helado (grietas y burbujas
  bajo el hielo), camino de tierra/piedra (guijarros, losas,
  variante con nieve), montaña por altura (roca→escarcha→nieve→
  cima, bloques y grietas), acantilado (estratos + grietas pixel),
  orillas y espuma escalonadas en bloques de 8px, y subterráneo
  (suelo de losas por tema de cámara, pared de roca, río oscuro
  animado). Decoración pixel-art: copas de árbol/selva, pinos
  (con nieve), palmeras (frondas escalonadas + cocos), cactus,
  hierba alta, flores, arbustos con hojas pixel; puentes con
  vetas y clavos; boca de cueva con facetas.
- Se mantiene: degradado por ambiente y mezcla entre biomas,
  colisiones/spawns/puentes/cuevas/agua/montañas intactos (solo
  cambió el dibujo), nítido sin suavizado, rendimiento móvil con
  patrones cacheados.
- Foto `terreno_reloaded.jpg` (1280×720, 12 entornos; composición
  con las mismas paletas/patrones, no captura). Verificado con
  `node --check`, `prueba_pasto.js` (PASTO+TERRENO OK: patrones de
  los 11 biomas + camino/roca2-6/cueva cacheados),
  `prueba_mapa_agua.js`, `prueba_montanas.js`,
  `prueba_subterraneo_comida.js`, `prueba_cuevas_excavar.js` y
  `prueba_mapa_grande.js`, todas en verde.
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/`
  regenerados; solo cambian `repo_git/index.html` y README (los 10
  `datos_sprites_*.js` idénticos byte a byte, md5). Se publica
  cuando Pepeno diga «súbelo», junto con lo acumulado sin subir.

## 🎮 Menú de jugar + pantalla de carga + guardado + interacciones (SIN SUBIR)
- Pepeno pidió menú de jugar, pantalla de carga, guardar el progreso
  y más interacciones. Flujo nuevo: **menú principal** horizontal
  (fondo de bioma animado con Pokémon caminando, sprites reales;
  Jugar/Continuar, Nueva partida, Cómo jugar, Álbum, Créditos;
  nombre y servidor ahí) → **3 ranuras** → nombre/entorno →
  nacimiento aleatorio → **pantalla de carga** → mundo. Continuar
  salta directo a tu partida.
- **Carga real por etapas** con barra y %: Pokédex, sprites de tu
  especie y 8 vecinos del bioma (espera decodificación), celdas del
  entorno por chunks con `await` entre tandas (no congela el móvil),
  minimapa, ecología/recuperar historia. 11 tips documentales
  rotando. Igual en local y en GitHub partido (mismo template).
- **Guardado**: 3 ranuras en localStorage (`mn_ranura_1..3`) con
  nombre, especie y miniatura, nivel, bioma y fecha/hora. Automático
  cada minuto, al dormir, al salir/ocultar la pestaña; manual en
  pausa (P/⏸️). Continúas donde ibas: posición y zona
  (superficie/subterráneo, con cueva y regreso), vida/hambre/XP/
  nivel/especie evolucionada, inventario, cofre y refugio,
  madriguera, ataques equipados, eventos vistos (álbum), hora del
  día, clima, biomas/subzonas/cámaras visitadas, entradas de cueva
  abiertas, marcadores, amistades y rocas empujadas. Borrar con
  confirmación. **Exportar/importar JSON** por ranura y desde pausa
  (validado y saneado: especie existente, números clampados,
  catálogos de comida/materiales). Multijugador: nombre/servidor de
  la ranura se respetan y el progreso local persiste entre sesiones.
  localStorage lleno/bloqueado: aviso amable, el juego sigue y se
  sugiere exportar.
- **Más interacciones** con F o botón contextual ✋ (móvil, cambia
  según lo cercano; no tapa controles): hablar con salvajes
  (acariciar ❤️, jugar 🎾, dar comida de tu mochila según su dieta,
  invitar compañero 🐾 con 3 corazones —te sigue ~3 min, se renueva
  acariciando—, sentarse/dormir junto 😴 con cura extra; los
  agresivos gruñen 💢), empujar rocas 🪨 (tierra/roca/lucha,
  grandes o Nv.12+: descubre comida o cueva oculta), sacudir
  árboles 🌳 por fruta, pescar 🎣 en orillas con espera y pez según
  zona (mar/helada/pantano/río), marcar lugares 📍 con M (12, en
  minimapa, guardados) y **álbum** 🎬 de eventos documentales
  vistos/ayudados/robados (L o menú/pausa).
- Implementación en secciones claras `MENU-GUARDADO` del template
  (script reproducible `integrar_menu_guardado.py`, idempotente;
  aplicado sobre el template ya con el terreno Reloaded, sin pisar
  ese trabajo). Pausa congela la simulación; salir al menú guarda y
  cierra el WebSocket.
- Verificado: `node --check`, `prueba_menu_guardado.js` nueva
  (MENU-GUARDADO OK: guardar/cargar ranura completa, borrar,
  exportar/importar + rechazo de basura, continuar
  posición/inventario/refugio/subterráneo, almacenamiento lleno,
  amistad/comida/compañero que sigue, roca/árbol/pesca/marcador/
  álbum) y el resto de pruebas en verde (ecología sigue flaky como
  antes: pasa unas corridas y falla otras; nacimiento actualizado
  al nuevo flujo con carga). Fotos `menu_principal.jpg` y
  `ranuras_guardado.jpg` (1280×720, composición con sprites reales,
  no capturas; script `vista_menu_guardado.py`).
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/`
  regenerados (cada archivo <3.5 MB; incluye también el terreno
  Reloaded sin subir). Se publica cuando Pepeno diga «súbelo»,
  junto con todo lo acumulado sin subir.

## 🌊🪽🗺️ Agua inmersiva, vuelo y mapa más grande (2026-12-17, SIN SUBIR)

- **Agua/mar inmersivos:** oleaje animado con espuma que avanza y
  retrocede en la orilla, mareas según la hora, crestas en mar
  abierto, fondo visible (arena, algas, corales, sombras de peces),
  reflejos de sol/luna, burbujas, salpicaduras al entrar/saltar/
  aterrizar, estela con ondas, anillos de lluvia y cascadas con
  niebla, espuma y arcoíris. **Corrientes** que empujan al nadar:
  el río baja al mar, los afluentes corren a su desembocadura, el
  lago gira, hay remolinos 🌀 y en tormenta las olas grandes
  zarandean y nadar cuesta más. Vida acuática visible con culling:
  peces saltando, bancos bajo la superficie, tortugas, tentáculos
  en el mar y aves pescando en picada (partículas con tope móvil).
- **Vuelo 🪽:** 212 especies vuelan (110 fuertes de tipo volador/
  alas claras + 102 planeadores/levitadores; Doduo/Dodrio no, sin
  alas). Despegar/aterrizar con **V** o botón **🪽** (pasa a
  🛬 ATERRIZAR), **Espacio/S** en el aire = altura bajo/alto.
  Sombra que se achica, cruza agua/acantilados/árboles/montañas,
  más velocidad y más hambre; aterriza donde sea salvo agua
  profunda si no nada. Viento acelera, tormenta/huracán obliga a
  bajar (busca orilla si estás sobre el mar). 94 especies con
  animación PMD real de vuelo (FlapAround/Hover/Float, hojas
  reconstruidas incrementalmente a resolución completa) y 118 con
  respaldo walk/idle + aleteo/balanceo por código. Salvajes:
  migración en V, caza desde el aire, percha para dormir, presas
  que escapan volando. La revelación de nacimiento dice si vuelas
  (o si volarás al evolucionar), el compañero volador sigue por el
  cielo y el multijugador sincroniza vuelo/altura (servidor local
  actualizado, **sin desplegar**: hay que redesplegarlo en Render
  para que el vuelo se vea en línea; con el servidor viejo el juego
  sigue funcionando sin sincronizar el vuelo).
- **Mapa más grande: 43200×32400** (antes 32400×24300; +78% de
  área) sin mover el continente viejo: **continente este** (tundra,
  glaciar, bosque de bambú, sabana dorada, cañón rojo), **continente
  sur** (manglar, sabana del sur, arrecife de coral) e **isla
  volcánica** al sureste, con **archipiélago** de islitas en los
  canales. Dos puentes de tierra (noreste y suroeste) para llegar
  caminando; también nadando o volando. 8 terrenos nuevos con
  paleta/decor propios (acacias, bambú, corales), comida,
  materiales, clima, refugio según bioma, pools de vida salvaje y
  2 eventos documentales cada uno (64 en total, 20 biomas). 5
  entornos de nacimiento nuevos (sabana, bambú, manglar, glaciar,
  isla volcánica; 12 en total, sigue aleatorio sin legendarios).
  Ríos nuevos (cañón, bambú, manglar, glaciar, sabana del sur),
  puentes, cascadas, relieve (cima del glaciar y cráter de la isla
  nivel 3), 7 bocas de cueva nuevas (41 en total) con la **Gran
  Cámara de Cristal** ampliada y galerías que conectan todo bajo
  tierra. Minimapa más grande y legible (168×126). Guardado
  compatible (posiciones acotadas al mapa nuevo) y límites de
  multijugador cliente/servidor local actualizados. Rendimiento:
  todo sigue por celdas/culling; el costo por frame depende de la
  vista, no del tamaño del mapa.
- Verificado: `node --check`, `prueba_agua_vuelo.js` nueva (TODO OK:
  marea/oleaje, corriente empuja, remolino, vuelo cruza río con
  animación fly, aterrizaje seguro, no-volador no despega, presa
  escapa volando, tormenta baja), `prueba_mapa_grande.js`
  actualizada (BFS terrestre llega a los 12 spawns, 41 cuevas,
  picos y puentes; decor en vista ≤194) y el resto de pruebas en
  verde (ecología flaky como antes: pasa unas corridas y falla
  otras; nadando en verde en las repeticiones). Fotos
  `agua_vuelo.jpg` + `agua_vuelo.gif`, `minimapa_nuevo.jpg` y
  `terreno_sabana.jpg` (composiciones con sprites reales y
  geografía real muestreada, no capturas; script
  `vista_agua_vuelo_mapa.py`).
- **Estado: SIN SUBIR.** Local un solo HTML (~36.1 MB) + `repo_git/`
  regenerados (index ~1.63 MB + 10 `datos_sprites_*.js` de
  3.23–3.39 MB, todos <3.5 MB; las hojas cambiaron por la
  animación fly, así que los md5 son nuevos). Nada de push: se
  publica cuando Pepeno diga «súbelo», junto con todo lo acumulado.

## 🤿 Profundidad del agua y buceo (SIN SUBIR)

- **4 niveles de profundidad** en todo el agua: orilla somera (se ve
  el fondo: arena, algas, corales), agua media, agua profunda
  (sombras grandes abajo) y abismo en mar abierto (casi negro, con
  lucecitas). El color oscurece en degradado por tile y el minimapa
  pinta el agua profunda/abismo más oscura. Lagos grandes profundos
  en el centro, arrecife medio, pantano somero, río centro medio.
  Chip de clima con nivel y metros cuando nadas.
- **Buceo con G o botón 🤿** (Espacio/S bajo el agua = subir un
  nivel): acuáticos fuertes bajan hasta el abismo, anfibios curados
  (Clodsire y cía.) a lo profundo, quien sabe nadar a agua media y
  quien no nada solo chapotea en la orilla. Barra de aire 🫧:
  el fuerte casi no gasta en media y gasta despacio en
  profunda/abismo; el anfibio sale a respirar seguido. Sin aire:
  emerges tosiendo (-6 PS). Presión/frío en profunda/abismo: más
  hambre. Velo submarino azul con rayos de luz y lucecitas.
- **Vida por profundidad:** superficie (Wingull, Lotad, Psyduck),
  media (bancos), profunda (Sharpedo, Gyarados, Tentacruel,
  Wailord) y abismo (Chinchou/Lanturn con luz, Relicanth, Huntail,
  Gorebyss). Los pools cambian con la profundidad del punto; los
  salvajes de profundidad se ven como sombra desde la superficie y
  nítidos cuando buceas. **Sombra enorme** que sube desde abajo en
  agua profunda/abismo con aviso documental: si te quedas buceando
  puede aparecer Sharpedo/Gyarados.
- **10 tesoros hundidos** (perla 🦪 objeto nuevo, cristal, escama,
  coral) y **6 cuevas submarinas** que se recogen buceando encima;
  quedan guardados en la partida. Refugio de coral nivel 2+: arco
  con burbujas que te rellenan el aire cerca. 4 eventos
  documentales nuevos de profundidad (68 en total): luces en el
  abismo, la sombra que sube, tesoro del arrecife y dueño del lago.
- Arreglo de paso: el límite de nado/caminata del mar quedó en el
  mapa nuevo (43200×32400); antes cortaba en 32100/23970 y el mar
  abierto del sur/este no se podía nadar entero.
- Verificado: `node --check`, `prueba_profundidad.js` nueva (TODO
  OK: niveles, capacidad, aire, tesoros/cuevas en agua, buceo al
  abismo, sin aire emerge, sombra con aviso, pool del abismo) y el
  resto de pruebas en verde salvo ecología flaky como antes (pasa
  unas corridas y falla otras, sin relación con esto). Vista
  `profundidad_buceo.jpg` + `.gif` (composición con sprites reales,
  script `vista_profundidad.py`).
- **Estado: SIN SUBIR.** Local un solo HTML (37,940,074 bytes) +
  `repo_git/` regenerados (index 1,657,408 bytes + 10
  `datos_sprites_*.js` de 3.23–3.39 MB, todos <3.5 MB; los datos
  quedaron idénticos, solo cambió el index). Servidor local con
  buceo sincronizado, sin desplegar. Se publica cuando Pepeno diga
  «súbelo», junto con todo lo acumulado.

## 🌄 Sprites de Pokémon Reloaded desde Mega (SIN SUBIR)

- Pepeno pasó un link de Mega: bajó sin cuenta por la API pública
  de Mega (descifrado con la clave del link, sin ejecutar nada).
  Archivo: **«Proyecto Reloaded The Last Beta 1.9.3.2.zip»**,
  207,668,736 bytes, SHA-256
  `c714e7127c870e3ef4ae285254c3c6e05f502eecb1e5c062d105a8403a4a8f8b`.
  Es el juego completo de F3R (GameMaker): 34,829 entradas,
  26,613 sprites de batalla `.gmspr`, 6,380 GIF, 1,216 WAV.
- **Revisión estática (sin ejecutar nada):** 3 EXE (juego +
  2 herramientas del propio fangame), 0 scripts
  (.bat/.ps1/.vbs/.js/.scr/.msi/.jar/.lnk), los 104 «.dll» son
  datos de texto del juego (ninguno es PE real), sin URLs raras en
  txt/ini. Sin evidencia de virus; como siempre, revisión estática
  no es garantía absoluta. El zip se borró de /tmp tras extraer.
- **Qué se pudo sacar:** los efectos de ataque y tiles del
  overworld van dentro del ejecutable GameMaker cifrado
  (entropía 8.0, protección GM8.1) y no se extrajeron sin
  decompilar; los efectos de ataques siguen siendo los pixel-art
  por código ya integrados. Sí salieron, de `data/`:
  **16 fondos de batalla «realistic»** (selva, bosque, pradera,
  playa, desierto, nieve, volcán, sabana, bambú, manglar, glaciar,
  isla volcánica, cueva, mar, pantano, río; 480×270, ~454 KB) y
  los **iconos de categoría** físico/especial/estado.
- **Integrado:** fondo del entorno en la revelación al nacer,
  fondos rotando cada 9 s en el menú principal (con los Pokémon
  paseando encima) e icono de categoría en el chip de ataque.
  Créditos a F3R / Pokémon Reloaded, uso no comercial, en menú,
  revelación y pantalla de créditos. Assets en
  `workspace/mundo_natural/sprites_reloaded/`, integrador
  `integrar_reloaded.py`, prueba `prueba_reloaded.js` (OK) y vista
  `reloaded_fondos.jpg`.
- **Estado: SIN SUBIR.** Local un solo HTML (38,549,117 bytes) +
  `repo_git/` regenerados (index 2,266,451 bytes; los 10
  `datos_sprites_*.js` idénticos). Se publica cuando Pepeno diga
  «súbelo», junto con todo lo acumulado.

## ⚔️🌄 Reloaded descompilado: sprites de ataques + suelos (SIN SUBIR)
- Pepeno: «Descompilalo». El ejecutable de Pokémon Reloaded The Last
  Beta 1.9.3.2 es **GameMaker 8.0** (no Studio: no hay data.win).
  Se descifró el gamedata embebido con la tabla de sustitución del
  propio EXE (formato documentado, descifrador propio en C, sin
  ejecutar el juego ni tocar su código) y se catalogaron **3900
  sprites y 270 backgrounds**.
- Integrado: ~41 sprites reales de efectos de ataque (spr_Llamarada,
  spr_ChorroAgua, spr_Hoja, spr_Rayo, spr_BolaSombra, spr_Tornado2,
  spr_psicoataque, spr_BolaVoltio, spr_explosion_fire…) mapeados a
  las formas del sistema de ataques, así los 103 ataques usan el
  sprite real de Reloaded (la forma `note` sigue procedural), y 18
  suelos `bck_*` reales por bioma (bck_cesped, bck_cespedBosque,
  bck_arena, bck_nieve, bck_cueva1, bck_ocean…) como base del
  patrón de terreno, con el detalle por código encima. Créditos a
  F3R, uso no comercial; sin redistribuir código del juego.
- Assets: `workspace/mundo_natural/sprites_reloaded/fx_atlas.png` +
  `suelo_atlas.png` (con mapas JSON); integrador
  `integrar_reloaded_decomp.py`; prueba `prueba_reloaded_decomp.js`;
  vista `reloaded_descompilado.gif/.jpg`.
- **Estado: SIN SUBIR.** Local un solo HTML (38,649,632 bytes) +
  `repo_git/` regenerados (index 2,366,966 bytes + 10 datos). Se
  publica cuando Pepeno diga «súbelo».

## 🌄 Terreno generado desde tiles de Reloaded (2026-12-17, SIN SUBIR)
- Pepeno: «Del terreno úsalo para generar el mio». El terreno ya no es
  solo el suelo bck_* de base: se genera desde los tiles reales de
  Pokémon Reloaded (F3R, descompilado GM8.0, no comercial con crédito).
- Generación por bioma: base espejada sin costuras + 16 parches
  recortados del mismo tile con flips (patrón cacheado 128×128),
  variantes recoloreadas donde falta tile (manglar, arrecife, helada,
  tundra, isla volcánica) y detalle propio nuevo para sabana, manglar,
  arrecife, cañón, glaciar, bambú, isla volcánica y tundra.
- Caminos desde bck_tierra, roca de montaña por altura desde
  bck_cueva2/bck_tierra/bck_hierba5/bck_nieve recoloreados, pared de
  cueva bck_cueva2 oscurecido, agua de cueva bck_ocean2 oscurecido y
  suelos de cueva alternando bck_cueva1/bck_cueva2.
- Transiciones entre biomas con el patrón real del vecino desvanecido
  (ya no velo de color), orilla con tile bck_playa y cara de
  acantilado con textura de roca real por altura.
- Colisiones, mapa 43200×32400, clima, guardado y menú intactos.
- **Estado: SIN SUBIR.** Local un solo HTML + `repo_git/` regenerados;
  los 10 `datos_sprites_*.js` idénticos byte a byte, solo cambiaron
  `repo_git/index.html` y `README.md` de esta vuelta (más lo acumulado).

## ⚡ Lag y bugs arreglados (SIN SUBIR)
- **Bug grave**: `distSegmento` estaba definida dos veces y la de cuevas pisaba a la de geografía: los caminos de tierra y los ríos afluentes no se detectaban (NaN). Renombrada a `distSegmentoSub`; caminos y afluentes ya existen en el mapa.
- **Caché de geografía por tile**: bioma/altura/camino/fango/hielo/profundidad/luz se calculan una vez por tile (antes ~1.488 llamadas/frame a 900×420). Medido en simulación: rejilla de 30 frames 470ms → 17ms (~28×).
- **Decor pixel-art pre-renderizada**: cada copa de árbol eran ~136 fillRect/frame; ahora 1 drawImage por ejemplar.
- **HUD/minimapa con throttle** (~12 Hz y ~8 Hz) y chip de ataque/botones sin reescribir innerHTML 60×/s.
- **DPR adaptativo**: arranca en 1.5 (antes 2 = 4× píxeles) y baja a 1 si el FPS cae; sube si sobra.
- En menú ya no se dibuja el mundo entero; en pausa se dibuja a ~10 fps.
- Pruebas: nueva `prueba_lag_bugs.js`; ecología con azar con semilla y escenario de caza aislado (antes flaky); pasto actualizado al código nuevo.
- Regenerado local un solo HTML + `repo_git/` listo, **sin publicar** hasta que Pepeno diga «súbelo».
- Bugs extra de la auditoría: guardado ya no recorta el mapa nuevo al viejo (continuar en sabana/manglar/isla volcánica ya no te teletransporta), evolucionar nadando a una forma que no nada te deja en la orilla, empezar partida nueva ya no hereda cueva/evolución/marcadores de la anterior, HTML escapado en ranuras/álbum/marcadores importados y sessionStorage protegido.

## 🌳 Bug: sacudir el árbol te dejaba pillado (SIN SUBIR)
- Pepeno jugando: «cuando sacudes el árbol te quedas pillado». Causa:
  `sacudirArbol` ponía `anim='attack'`, `accion=22`,
  `accionTipo='sacudir'`, pero `accion` solo se liberaba si
  `accionTipo===anim` al acabar el ciclo de animación. Nunca coincidía,
  `accion` quedaba >0 para siempre y el movimiento exigía `accion===0`.
  Mismo patrón en empujar roca, acariciar, excavar y construir refugio.
- Arreglo: `jugador.accion` ahora es un temporizador que baja con `dt`
  cada frame y se libera solo (con timeout de seguridad), y las
  interacciones (sacudir/empujar/caricia/excavar/construir) se cancelan
  al moverte. Pescar ya se cancelaba al moverse y construir alejándote
  con reembolso; dar comida no bloqueaba. Reset de acción al empezar
  partida y al salir al menú; no se apilan interacciones.
- Regresión nueva `prueba_sacudir_arbol.js`: sacudir y moverse en 4
  direcciones, quieto, repetir, junto a agua/acantilado/puente y todas
  las interacciones hermanas.
- Regenerado local un solo HTML + `repo_git/` listo, **sin publicar**
  hasta que Pepeno diga «súbelo». Solo cambiaron los `index.html` y
  este README/NOTAS; los 10 `datos_sprites_*.js` idénticos byte a byte.

## ✨ Gráficos mejorados (SIN SUBIR)
- Iluminación día/noche rica: crepúsculo dorado al amanecer/atardecer,
  noche azul con halo cálido alrededor del jugador y viñeta suave
  cacheada (también en cuevas). Sustituye al velo plano de antes.
- Sombras suaves cacheadas (un drawImage) que se estiran y cambian de
  lado según el sol, con sombra de contacto pegada a los pies.
- Detalle fino disperso por bioma (matitas, flores, piedritas, huellas
  en nieve), caminos con relieve de luz/sombra y oclusión ambiental al
  pie de los acantilados.
- Ataques con destello de impacto según tipo, evolución con anillo de
  luz, rayos y estrellitas, y daño flotante más grande con rebote.
- HUD/minimapa/botones/menú pulidos: panel con cristal, barras con
  brillo, botones táctiles más grandes con relieve, anillo pulsante del
  jugador en el minimapa.
- Calidad adaptativa: si el FPS cae, bajan partículas/detalle/viñeta
  (nivel gráfico 2→0) sin perder nitidez de sprites; al sobrar, sube.
- Incluye el arreglo de sacudir el árbol (la acción se libera sola).
- Foto antes/después: `graficos_antes_despues.jpg`. Prueba nueva:
  `prueba_graficos.js`. Suite completa 28/28 en verde.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo» (repo_git listo:
  solo cambiaron index.html + README frente a lo publicado; los 10
  datos_sprites_*.js quedaron idénticos en contenido).

## 🎛️ Botones contextuales (SIN SUBIR)
- Pepeno: «También quítale los botones que no use el Pokémon». La
  botonera táctil solo muestra lo que tu Pokémon puede usar ahora:
  🪽 volar solo si vuela (y no bajo tierra; volando siempre queda
  aterrizar), 🤿 bucear solo si bucea y está en el agua (buceando
  queda emerger), E excavar solo excavadores (o en tu madriguera
  para salir), B comer solo con comida en la mochila o alcanzable
  cerca (nodo, arbusto, hongo, peces/algas nadando, sol/insectos
  según dieta), 🏠 refugio solo con materiales completos para
  construir, construyendo o con refugio propio, y ✋ interactuar
  solo cerca de algo (salvaje, roca, árbol, orilla para pescar o
  cueva oculta bajo tus pies, que el ✋ marca o abre si excavas).
- Siempre quedan atacar, cambiar ataque, saltar, dormir y mochila;
  joystick, chat y pausa igual. En el menú no sale botonera.
- Los botones visibles se reacomodan en ranuras junto al pulgar
  (abajo a la derecha, 62-68px), sin huecos ni encimes con el
  joystick ni el minimapa en horizontal. Al evolucionar se
  actualizan solos: si ganas vuelo aparece 🪽, si lo pierdes
  desaparece y aterrizas seguro (ya existía el aterrizaje).
- Las teclas (V/G/E/F/R/C) siguen existiendo y avisan breve si no
  aplican a tu Pokémon o situación. Marcar lugar sigue en M.
- Foto: `botones_contextuales.jpg` (Bulbasaur con 5 botones arriba,
  Squirtle en el río con 8 abajo). Prueba nueva:
  `prueba_botones_contextuales.js`. Suite completa 29/29 en verde.
- Incluye gráficos mejorados y el arreglo de sacudir el árbol.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo» (repo_git
  listo: solo cambiaron index.html + README frente a lo publicado;
  los 10 datos_sprites_*.js idénticos byte a byte).

## ⚡ Lag al cargar terreno (SIN SUBIR)
- Pepeno: «Quita el lag ala hora de cargar terreno». Causa medida: al
  cruzar a zona nueva el frame pagaba de golpe generar celdas enteras
  (mediana ~4.5 ms, p95 ~7.9 ms, peor ~21.7 ms en escritorio; en móvil
  más), datos de tiles nuevos, crear el patrón del bioma al entrar y,
  cada cierto rato, el vaciado total de la caché de tiles que
  recalculaba la vista completa (~22 ms). Las rocas empujadas además
  generaban hasta 16 celdas de golpe cada 12 frames.
- Arreglo: precarga en anillo alrededor del jugador y hacia donde se
  mueve, con presupuesto de ~1.1-2.4 ms por frame según calidad
  adaptativa (time-slicing). Las celdas se generan por pedazos con un
  generador (`generarCeldaGen`/`avanzarCelda`, misma semilla: celda
  idéntica a la de antes, verificado por hash contra la versión
  anterior), los tiles de geografía se adelantan por filas, los
  patrones de bioma/terreno se precalientan uno por frame (también en
  el menú y en la pantalla de carga) y el dibujo ya nunca genera
  celdas en el frame: lo que falte aparece en los siguientes frames.
- Geografía exacta más barata (mismos resultados): costas solo cerca
  del mar, altura sin pagar esAgua/esPuente sin meseta, sin `**2` ni
  `Math.hypot` en los caminos calientes. Celda completa: mediana
  ~2.0-2.7 ms; tile nuevo: ~48 µs → ~13 µs; rejilla completa tras
  vaciado: ~22 ms → ~3.2 ms. La caché de tiles ya expulsa solo los
  2500 más viejos, nunca se vacía entera. Hojas de sprites con
  `decoding='async'`.
- Medición (simulación volando a 9 px/frame cruzando biomas, 900
  frames): peor precarga por frame ~3.0 ms, 0 frames >32 ms y 100%
  de celdas visibles listas antes de llegar. Prueba nueva:
  `prueba_carga_terreno.js`. Sin quitar contenido ni bajar nitidez.
- Incluye botones contextuales, gráficos mejorados y el arreglo de
  sacudir el árbol.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo» (repo_git
  listo: solo cambiaron index.html + README frente a lo acumulado;
  los 10 datos_sprites_*.js idénticos byte a byte, md5 verificados).

## 🌫️ Mapa con niebla de guerra (SIN SUBIR)
- Pepeno: «Ahora el mapa que solo muestre el terreno donde estés y
  no todo», y foto siempre de cómo quedó. El minimapa de superficie
  y el de la red subterránea solo muestran el terreno explorado: lo
  no visitado va en niebla oscura con borde suave (canvas de niebla
  cacheado de 72×54, un píxel por celda de 600px, escalado con
  suavizado; solo se rehace al revelar celdas nuevas).
- Se revela al caminar/nadar/bucear cerca (radio 1750), más volando
  (2700 bajo, 3900 alto) y menos bajo tierra (1150, rejilla
  separada). El revelado es barato: solo si te moviste >270px,
  cambiaste de zona o de radio. El minimapa muestra tu % explorado.
- Refugio, marcadores, evento ✨, bocas de cueva, nombres de cámara
  y otros jugadores solo salen en zona explorada o muy cerca
  (<2400px en tu misma zona).
- Guardado: lo explorado va en la ranura como bits en base64
  (3888 celdas por zona, ~650 caracteres por zona) y se restaura al
  continuar. Partida nueva: sin explorar salvo tu nacimiento
  (radio 2200). Partidas viejas sin niebla: se revela solo tu
  posición, tu refugio y tus marcadores, no todo el mundo.
- Foto: `niebla_mapa.jpg` (mapa real en niebla con solo el camino
  pradera→bosque→playa explorado, 4.9%). Prueba nueva:
  `prueba_niebla_mapa.js` en verde (revelar, ocultar, vuelo revela
  más, cueva menos, guardado ida/vuelta y corrupto).
- Incluye lag al cargar terreno, botones contextuales, gráficos
  mejorados y el arreglo de sacudir el árbol.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo» (repo_git
  listo: index.html + README; los 10 datos_sprites_*.js con los
  mismos tamaños de antes, todos <3.5 MB).

## 🧬 Habilidades de Quetzal + terreno GBA (SIN SUBIR)
- Pepeno subió la ROM de Pokémon Quetzal y pidió: «añade las
  habilidades de los Pokémon, terreno más parecido al de Pokémon».
  Lectura estática de bytes, sin ejecutar la ROM ni emulador; no se
  redistribuye la ROM. Créditos a los autores de Quetzal en el juego,
  uso no comercial.
- Extraído de la ROM: nombres de habilidades en español (320) y
  habilidades por especie (normal 1, normal 2 y oculta) de la tabla
  de stats, validada contra los stats base conocidos: calza en 878
  especies hasta la 905. Gen 9 (906-1025) va curada/respaldo por
  tipo porque su orden interno en Quetzal es otro. Total: 1018
  especies con habilidad asignada; el resto cae a habilidad por tipo.
- Cada Pokémon nace con UNA habilidad (12% la oculta si tiene),
  salvajes incluidos. Se muestra en la revelación de nacimiento, en
  el chip de ataque del HUD, al nacer/evolucionar por narración y se
  guarda en la ranura. Al evolucionar cambia a una de la nueva forma.
- Efectos jugables: Espesura/Mar Llamas/Torrente/Enjambre (poca
  vida), Intimidación, Agallas, Adaptable, Experto, Potencia Bruta,
  Multiescamas, Filtro/Roca Sólida, Sebo; inmunidades Levitación,
  Absorbe Elec./Agua (cura), Pararrayos, Colector, Piel Seca,
  Absorbe Fuego, Herbívoro, Come Tierra y Superguarda; Robustez
  aguanta con 1 PS; contacto Electricidad Estática/Cuerpo
  Llama/Punto Tóxico/Efecto Espora/Piel Tosca; velocidad Clorofila,
  Nado Rápido, Ímpetu Arena, Quitanieves, Pies Rápidos, Impulso;
  clima al aparecer Llovizna/Sequía/Chorro Arena/Nevada; Cura
  Lluvia, Hidratación, inmunidades a estados (Insomnio, Inmunidad,
  Ignífugo, Cuerpo Puro...); Recogida/Miel/Cosecha encuentran comida.
- Terreno más Pokémon/GBA: los tilesets de Quetzal salieron como
  gráficos LZ77 pero sin sus paletas/metatiles no salen limpios, así
  que la estética GBA se recreó por código sobre el suelo Reloaded
  cacheado: rejilla sutil de 16px, manchones de hierba alta con
  borde oscuro, flores, chevrones de agua y ondulaciones de arena,
  por bioma, sin tocar colisiones ni rendimiento (patrones cacheados).
- Foto: `habilidades_quetzal.jpg`. Prueba nueva
  `prueba_habilidades.js`; suite completa 32/32 en verde +
  `node --check` del template y de los generados.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo» (local un
  solo HTML ~38.7 MB; repo_git listo, index ~2.34 MiB + 10
  datos_sprites_*.js <3.5 MB; incluye niebla de mapa, lag de
  terreno, botones contextuales, gráficos y sacudir árbol).

## 🌳 Árboles con IA (SIN SUBIR)
12 árboles pixel-art generados con IA por bioma (frondoso, fruta, anciano,
pino, pino de nieve, palmera, selva, bambú, cactus, acacia, manglar y
quemado de volcán), con colisión y sacudida como antes.

## 🕳️ Cuevas con IA (SIN SUBIR)
7 bocas nuevas con sprites generados con IA por bioma y 7 cámaras
temáticas (hongos luminosos, fósiles, cristal gigante, hielo, lava,
tesoro y lago subterráneo ampliado): 48 bocas y 15 cámaras conectadas.

## ⛏️💎 Fondo de cuevas + vetas minerales excavables (SIN SUBIR)
- Fondo interior más rico por código cacheado/calidad adaptativa, sin
  regresar lag: paredes con capas, estratos y grietas; suelo con
  piedritas, grietas y destellos minerales; charcos con onda y reflejo;
  estalactitas arriba con gota cayendo, estalagmitas abajo de varios
  tamaños y columnas donde se juntan, con paleta por tema (roca, hielo,
  lava, cristal, hongos, fósil, lago). Brillo de cristales/hongos/vetas
  raras, polvo cayendo en la luz y luz alrededor del jugador.
- Vetas minerales visibles en paredes/suelo dentro de la cueva, que se
  excavan ya dentro con E/botón contextual si tu Pokémon excava o tiene
  garra (tierra/roca, acero, lucha, Sableye y curados): carbón, hierro,
  cobre y mineral comestible cerca de la superficie; cristal y oro en
  profundidad 2; gema, fósil mineral y piedra evolutiva (objeto especial)
  en profundidad 3. Aviso «algo brilla en la pared» para vetas raras.
- Las vetas se agotan (×2-4), quedan como roca picada y se regeneran
  con el tiempo. Van al inventario (si la mochila está llena no se pierde
  la veta): el mineral se come según dieta; hierro/cobre/oro/gema/
  cristal/carbón refuerzan el refugio desde la mochila junto a él; con
  gema u oro puedes intercambiar con un salvaje que cargue algo; la
  piedra evolutiva da XP y despierta la evolución aunque falte la
  condición del lugar (no salta el nivel).
- Los salvajes de cueva también excavan vetas: los que comen minerales
  y Sableye (busca gemas/cristal/oro) se las comen; otros cargan el
  mineral y puedes intercambiar.
- Arreglos de paso: bloque duplicado de árboles IA que rompía el script
  (node --check ahora pasa en template y generados) y evento de hongos
  luminosos con Parasect en vez de Shiinotic (sin sprite PMD).
- Foto: fondo_cuevas_minerales.jpg. Prueba nueva
  prueba_fondo_cuevas_minerales.js; suite completa 35/35 OK.
- **SIN SUBIR a GitHub** hasta que Pepeno diga «súbelo»: local un solo
  HTML (39,174,193 bytes) + repo_git listo (index 2,902,556 bytes +
  10 datos_sprites_*.js de 3,232,907 a 3,390,385 bytes, todos <3.5 MB),
  con todo lo acumulado sin subir.

## ✨ Todo con fotos IA (SIN SUBIR)
24 sprites pixel-art generados con IA para decor, comida/materiales, refugios, puente, letrero y madriguera, con atlas cacheado y respaldo por código. Foto: todo_ia.jpg en la carpeta del juego local.

## 🌳 Árboles de las láminas de Pepeno (SIN SUBIR)
31 variantes recortadas de sus 3 láminas pixel-art, sin piso/cuadro de
pasto pegado ni sombra de lámina, y sin los árboles viejos/IA anteriores
(solo quedan los de sus láminas y su árbol suelto frondoso). Foto:
arboles_laminas.jpg en la carpeta local.


> SIN SUBIR (2026-12-19): 3 tipos de casa y todo lo acumulado. Al publicar, subir también el nuevo `datos_extra.js` junto al index y los `datos_sprites_*.js` (ningún archivo pasa de 3.5 MB).
