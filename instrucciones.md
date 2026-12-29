# Santa Olalla · Cómo construimos el pueblo en 3D

**El misterio del Conde Orgaz · Santa Olalla (Toledo) · 29 de diciembre de 2026**

Para probar el mapa, empieza por dar la vuelta al Ayuntamiento a pie. Desde arriba, una fachada que invade un metro de acera parece bien colocada. A ras de suelo, el personaje se atasca en la esquina. Si mueves solo la fachada visible, se sigue chocando con una pared que ya no está.

Esta guía cuenta cómo se pasó de los datos del municipio a un pueblo que se puede recorrer en el navegador. Sigue el ejemplo del [cuaderno de Palma de Open City](https://github.com/NicoRuedaA/open-city/blob/main/docs/aprendizaje/palma.md). Si quieres empezar por tu localidad, ve al [ejercicio de la primera calle](#ejemplo). Se puede hacer sin descargar el juego.

## Índice

1. [Alcance y fuentes](#alcance)
2. [El pueblo en cifras](#pueblo)
3. [En qué orden se hizo](#historia)
4. [Cartografía, recursos y atribución](#datos)
5. [De los datos a la escena](#generacion)
6. [Dónde hubo que intervenir a mano](#ajustes)
7. [Qué se midió y qué se descartó](#medidas)
8. [Fallos y cómo reproducirlos](#fallos)
9. [Cómo empezar otra localidad](#otra)
10. [Qué queda por comprobar](#pendientes)
11. [Referencias y comprobaciones](#fuentes)

<a id="alcance"></a>

## 1. Alcance y fuentes

Santa Olalla es un juego de navegador ambientado en el casco urbano y parte de sus alrededores. Se puede explorar a pie o en coche y seguir los diez capítulos de *El misterio del Conde Orgaz*. Aquí se describe la versión 3D de `game.html`, con JavaScript, Three.js r160 y WebGL.

Este repositorio reúne la documentación. El motor, los modelos, las imágenes y los datos procesados se mantienen en el proyecto del juego. Las rutas de archivo identifican los componentes que intervienen en cada paso. El ejercicio de la sección 9 es independiente.

El proceso se ha reconstruido a partir de los generadores del mapa, la lógica del juego, las pruebas automáticas, los créditos, las notas de rendimiento e iluminación y 69 propuestas de cambio integradas hasta esta revisión. Los recuentos del mapa y las pruebas de rutas se han repetido para la guía. Las mediciones de descarga y dibujo proceden de los ensayos históricos que se identifican en la sección 7.

<a id="pueblo"></a>

## 2. El pueblo en cifras

| Medida | Valor | Cómo interpretarla |
| --- | ---: | --- |
| Extensión del recorte | 2.046 × 2.004 m aprox. | Rectángulo de trabajo con campo en los bordes |
| Rejilla de juego | 1.023 × 1.002 casillas | Cada casilla mide 2 × 2 m |
| Cuadrícula de carga | 16 × 16 zonas | 128 m de lado por zona. Las del borde pueden quedar incompletas |
| Líneas de vías | 271 | 13 principales, 196 de calle y 62 de camino. Una calle puede ocupar varias líneas |
| Red para coches | 1.515 nodos y 1.644 tramos | Vías principales y calles |
| Red a pie | 2.463 nodos y 2.640 tramos | Incluye los caminos |
| Otros registros vectoriales | 64 áreas, 6 cursos de agua y 1.632 posiciones de árboles | Son datos del juego, sin valor de inventario municipal |

### Tres recorridos para probar lo que se ve y lo que se puede hacer

- **Plaza Reyes de España, Ayuntamiento y Ambrosio Hierro.** Recorre las dos aceras y gira junto a la puerta del Ayuntamiento. Aquí se ven los fallos de alineación.
- **Voluntarios y Conde de Orgaz.** Sube y baja por la escalinata de El Punto. Los pies deben seguir los peldaños y los muros han de impedir que cruces de una cota a otra por el lateral.
- **Avenida y piscina municipal.** Baja la cuesta y vuelve por el mismo sitio. Comprueba en ambos sentidos el apoyo de los pies, las ruedas y las sombras.

<a id="historia"></a>

## 3. En qué orden se hizo

Las fechas indican cuándo se abrieron los cambios que después se integraron. Las primeras versiones del mapa ya existían al empezar este registro.

| Fecha de 2026 | Trabajo | Qué permitió comprobar |
| --- | --- | --- |
| 24 nov. | Fiesta, autocar, tráfico y mandos táctiles | Si cabían el coche, el banco y la parada junto a la escalinata |
| 25 nov. | Alineación de calles, Ayuntamiento, ermitas e inicio de la investigación | Si las fachadas dejaban paso y se podía llegar a los personajes |
| 26 nov. | Conversaciones, comercios y diez capítulos | Si los mismos lugares servían para explorar y avanzar en la historia |
| 27–29 nov. | Desniveles, piscina, arroyo, fusión de geometría, cielo y efectos | Qué costaba dibujar el centro y dónde se separaban el suelo y los personajes |
| 9–12 dic. | Perfiles de calidad, GPS, cinemáticas y atmósfera | Qué podía reducirse en el móvil y qué dependía del dispositivo |
| 21 dic. | Reutilización de la ruta visible y retirada de derrapes caducados | Cuánto trabajo se repetía con el coche parado |
| 25 dic. | Carga por zonas y luz precalculada, primero en la plaza y luego en el mapa completo | Qué había que descargar antes de empezar y qué podía esperar |
| 26 dic. | Guardado local, materiales y apoyo de personajes | Si se podía retomar un capítulo y si los vecinos se veían bien de cerca |
| 29 dic. | Suspensión, clima, sonido, compresión y reintentos de carga | Si se mantenían las trayectorias en seco, cómo cambiaba el agarre en mojado y cuánto tardaba el arranque |

<a id="datos"></a>

## 4. Cartografía, recursos y atribución

| Fuente | Qué aportó | Qué conviene conservar |
| --- | --- | --- |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) mediante [Overpass](https://overpass-turbo.eu/) | Ejes de calles, caminos, plazas, agua, usos del suelo y algunas construcciones | Consulta, fecha, límites, respuesta original y atribución © OpenStreetMap contributors. El proyecto identifica la base derivada de OSM bajo ODbL |
| [Dirección General del Catastro, INSPIRE](https://www.catastro.hacienda.gob.es/webinspire/) | Huellas, patios, usos y plantas de las partes de edificio | Producto Edificios (BU), municipio 45159, datos del 21 de agosto de 2026. Guardar la procedencia y el sistema de coordenadas |
| [IGN y CNIG](https://centrodedescargas.cnig.es/CentroDescargas/modelos-digitales-elevaciones) | Prueba de relieve con MDT05 del PNOA, remuestreado a 16 m | © Instituto Geográfico Nacional, CC BY 4.0 según los créditos del proyecto. Registrar también el remuestreo |
| [Wikimedia Commons](https://commons.wikimedia.org/), [ambientCG](https://ambientcg.com/) y [Poly Haven](https://polyhaven.com/) | Fotografías de edificios, texturas y cielo | Para cada pieza, guardar autor, enlace, licencia y modificaciones. El cielo usado es [Kloofendal 48d Partly Cloudy, de Greg Zaal](https://polyhaven.com/a/kloofendal_48d_partly_cloudy_puresky) |

En los vehículos y personajes se mezclan recursos de distintas procedencias. Antes de compartir un modelo o una textura, comprueba su ficha individual. Un caso concreto fue el monovolumen. Al quedar dudas sobre la licencia del modelo anterior, se sustituyó por un diseño propio generado con `tools/familiar.mjs`. El archivo pasó de 126 a 42 KB.

<a id="generacion"></a>

## 5. De los datos a la escena

### 5.1. Fijar una esquina y una unidad

La esquina noroeste es el origen. El eje X crece hacia el este, Z hacia el sur e Y representa altura en la escena. El recorte de `tools/bbox.mjs` va de 40,0150 a 40,0330 de latitud y de −4,4440 a −4,4200 de longitud. La proyección de `src/raster.js` aproxima un grado de latitud a 111.320 m y ajusta la longitud con el coseno de la latitud norte.

Un mismo punto pasa por tres representaciones. Perder una conversión desplaza a la vez el GPS, las colisiones y los modelos.

| Representación | Unidad | Punto a 100 m al este y 60 m al sur del origen |
| --- | --- | --- |
| Escena y vías | Metros | X = 100, Z = 60 |
| Rejilla | Casillas de 2 m | Columna 50, fila 30 |
| Movimiento y física | 8 píxeles internos por metro | X = 800, Y = 480 |

Los píxeles internos pertenecen a la simulación. Cambiar la resolución de pantalla no modifica esa escala. Para comprobar la orientación, coloca un punto exactamente al este y otro al sur antes de cargar el municipio.

### 5.2. Preparar las dos fuentes

1. **Calles y suelo.** La consulta de `tools/fetch-osm.mjs` pide a Overpass la geometría de vías, edificios, plazas, zonas verdes, cauces y usos del suelo. Se conserva la respuesta en `data/osm-raw.json` para regenerar el mismo mapa incluso si cambia OSM.
2. **Huellas completas.** En el GML de edificios del Catastro se leen el uso y los anillos exteriores e interiores. Una manzana con patio necesita ambos. El conversor `tools/catastro.mjs` exporta las huellas a `data/catastro.json`.
3. **Partes con altura.** El generador `tools/buildings3d.mjs` lee directamente los GML de edificios y partes. Relaciona cada parte con el edificio por su referencia. En Santa Olalla se omiten las partes con menos de una planta sobre rasante.
4. **Conversión.** El conjunto usado aquí viene en ETRS89 / UTM 30N (EPSG:25830). Se convierte a latitud y longitud y después al sistema local. Al cambiar de municipio, lee el atributo `srsName` antes de elegir el huso.

### 5.3. Resolver duplicados y patios

La base de los volúmenes la forman las partes catastrales. Para una construcción de OSM se calcula la media de los vértices del contorno y se busca si cae dentro de una parte ya importada. Si coincide, se conserva la geometría catastral y, en casos como una iglesia, se puede cambiar el acabado. Si falta, se añade la huella de OSM con sus plantas o con una altura estimada.

La media de vértices puede caer fuera de una planta en L o dentro de un patio. Al adaptar el método, marca los casos dudosos y compara el área de solape de los polígonos, descontando los huecos. Una prueba pequeña con un patio cerrado y una casa anexa permite detectar duplicados antes de llenar el pueblo.

### 5.4. Construir el suelo y el volumen juntos

Se pintan primero los usos del suelo, después las vías, luego las plazas y aparcamientos y al final los edificios. Los patios se recuperan como espacio abierto. Antes de dibujar las casas se corrigen las huellas que pisan la calle. La misma corrección alimenta las colisiones y la geometría final.

| Salida del generador | Uso |
| --- | --- |
| `data/map.js` | Rejilla compacta de superficies y estilos, nombres de calles, marcas y punto de salida |
| `data/vector.js` | Líneas en metros para carreteras y rutas, áreas, árboles, cauces y lugares singulares |
| `data/buildings3d.js` | Contornos ajustados, huecos, estilo y plantas de cada volumen |

El generador de volúmenes deja una versión intermedia de las partes en `data/buildings3d.json`. La fase posterior, `tools/build-map.mjs`, aplica ajustes locales y vuelve a escribir la geometría de uso final. Si ejecutas solo la primera fase, puedes recuperar una fachada antigua sin actualizar la colisión.

### 5.5. Hacer que la calle sirva para jugar

El GPS de `src/real/ruta.js` une vértices con una clave redondeada a décimas de metro. Para localizar el origen y el destino busca el punto más cercano sobre un tramo, con un índice espacial de 40 m. Después calcula el recorrido con A*. Un jugador a pie puede entrar en un camino que el coche debe rodear.

En una misión, prueba el último tramo a pie. El GPS puede llegar a la calle correcta y dejarte al otro lado de un muro. Comprueba que se puede alcanzar la puerta, hablar con el personaje y volver a salir sin atravesar la fachada.

### 5.6. Cargar el entorno y calcular la luz

Al entrar se da prioridad a los primeros 90 m. El juego va incorporando las zonas cercanas en orden de distancia. Una pieza que ocupa varias zonas se mantiene mientras alguna esté cerca. El margen de descarga evita que, al cruzar repetidamente una esquina, se cree y destruya el mismo edificio.

| Distancia de referencia | Ligera | Pro |
| --- | ---: | ---: |
| Final de la niebla y radio general de carga | 340 m | 620 m |
| Descarga general al superar el radio más 70 m | 410 m | 690 m |
| Vecinos quietos | 150 m | 260 m |
| Farolas | 190 m | 400 m |
| Dibujo de coches | 230 m | 280 m |

La iluminación se ensayó en nueve zonas contiguas de la plaza, un cuadrado de 384 m de lado. Se extendió después a las 256 zonas. El suelo recibe luz desde un mapa cenital y las paredes la guardan por vértice. La posición y la normal permiten recuperar esa luz aunque se fusione la fachada con otras mallas. El sol directo y sus sombras se añaden durante el juego.

Se preparan tres variantes, día con cielo de degradado, día con cielo fotográfico y noche. Se carga solo la necesaria alrededor del jugador. Al mover una farola o cambiar un edificio, revisa también la luz de la acera de enfrente.

<a id="ajustes"></a>

## 6. Dónde hubo que intervenir a mano

### El Ayuntamiento y su jardín

El contorno catastral llegaba demasiado cerca del cruce. Se recortó la planta con líneas paralelas a las calles para dejar 1,80 m de separación respecto a la acera. Así se conservaron los lados rectos y se pudo cortar la esquina para formar el chaflán de la puerta. El jardín contiguo se recortó también para que terminase antes de la fachada del Bar Plaza.

**Prueba de aceptación.** Camina desde Ambrosio Hierro hacia la plaza, gira junto a la puerta y vuelve junto al jardín. Mira la esquina desde el otro lado de la calzada. Si la fachada parece recta pero el personaje da un salto lateral, revisa la huella de colisión.

### Las dos aceras de la avenida de la Constitución

Al encajar una fachada en el borde de la acera, mover un vértice compartido puede abrir una rendija en la casa contigua. Se preservaron esos vértices y se ajustó el frente de cada edificio. En los cruces hubo que repetir el proceso porque alejar una esquina de una calle podía meterla en la otra. También se revisaron las aristas largas que cortaban una curva aunque sus dos extremos estuvieran fuera.

### La ermita de San Blas

En las fuentes usadas para esta versión faltaba su planta. Se definió una huella propia en `src/real/ermitas-data.js` y se incorporó al mapa para que el personaje chocara con la ermita. Una buena comprobación para cualquier edificio manual es ocultar el modelo y recorrer su perímetro con las colisiones visibles.

### La piscina y las calles a distinta altura

El recinto de la piscina queda unos dos metros por debajo de la avenida. Una superficie puede verse bien desde la cámara y aun así dejar al jugador suspendido. Conviene consultar la altura del suelo en el punto de apoyo del personaje, las ruedas y la sombra. La prueba con relieve general del IGN se puede activar aparte. Los ajustes locales de escaleras y bordillos siguen siendo necesarios.

<a id="medidas"></a>

## 7. Qué se midió y qué se descartó

### 7.1. El coste de ver la plaza

Estas cifras proceden de una comparación histórica con tráfico y peatones, en un navegador sin GPU física y con el perfil móvil a 844 × 390. Cambiaron a la vez la carga por zonas, los recursos ligeros y la iluminación. La tabla permite comparar trabajo y memoria. No permite deducir los FPS de un teléfono.

| Medida | Antes | Tras la prueba de la plaza |
| --- | ---: | ---: |
| Descarga hasta poder jugar | 81,6 MB | 31,2 MB |
| Descarga acumulada tras recorrer el pueblo | 81,6 MB | 37,5 MB |
| Llamadas de dibujo en la salida | 1.772 | 1.136 |
| Triángulos en la salida | 2,68 millones | 1,47 millones |
| Memoria de texturas en la salida | 99 MB | 126 MB |
| Memoria de texturas tras la vuelta por la plaza | 180 MB | 162 MB |

El arranque descargó unos **50 MB menos**, aunque usó **27 MB más de texturas**. Parte de esa subida se explica por los mapas de sombras y luz y por corregir una reducción doble de texturas. Si solo se hubiera mirado la memoria inicial, habría quedado oculto lo que ocurría al terminar la vuelta.

En un segundo ensayo, al extender la luz de 9 a 256 zonas, la descarga inicial pasó de 31,2 a 32,2 MB. Tras recorrer el pueblo de día y de noche alcanzó 44 MB. Es importante anotar si el recorrido incluye un cambio de hora.

### 7.2. Compresión y tiempo hasta poder jugar

El 29 de diciembre se compararon dos versiones con otra base de partida. Se aplicó compresión Meshopt a los modelos y gzip a los datos. Se incorporaron una barra de progreso, reintentos y un botón para volver a intentar la descarga. Las columnas de esta tabla corresponden al mismo ensayo y se deben comparar entre sí.

| Hasta poder jugar | Antes | Después |
| --- | ---: | ---: |
| Descarga en móvil | 27,5 MB | 8,9 MB |
| Descarga en ordenador | 79,6 MB | 23,8 MB |
| Tiempo en móvil con conexión limitada a 10 Mb/s | 36,8 s | 19,0 s |

En la plaza de día, el perfil móvil pasó de 1.408 a 1.414 llamadas de dibujo y de 1,70 a 1,71 millones de triángulos. La mejora principal fue el tiempo de entrada. Hay que medir la fluidez durante la conducción por separado.

### 7.3. Qué mereció la pena

- **Agrupar por material y por zona.** Ventanas, rejas y molduras estáticas compatibles se dibujan juntas. Mantener el límite espacial permite descartar las que quedan fuera de cámara. Las piezas animadas, transparentes o con escala reflejada se tratan por separado.
- **Conservar la franja del GPS.** Las flechas pueden animarse sin reconstruir el camino. Se renueva al avanzar 75 cm o al invalidarse la ruta. En una simulación de 240 fotogramas, las reconstrucciones bajaron de 240 a 1 en reposo, a 8 caminando a 1,5 m/s y a 60 circulando a 12 m/s.
- **Separar la simulación del dibujo.** Un coche lejano puede seguir avanzando aunque se deje de dibujar. Al volver a la avenida hay que comprobar que el tráfico se ha movido.
- **Comprobar si bajar la resolución ayuda.** El perfil móvil puede ajustar los píxeles que dibuja. Si al llegar a escala 1 apenas gana velocidad, recupera la nitidez previa. Esto evita sacrificar detalle cuando el límite lo pone el dispositivo.

### 7.4. Dos ideas que se descartaron

| Prueba | Resultado | Decisión |
| --- | --- | --- |
| Separar los coches según proyectasen sombra o no | Entre un 7 y un 8 % menos de triángulos, pero entre un 5 y un 14 % más de llamadas de dibujo | Se retiró la división en dos grupos por modelo |
| Ocultar expresamente grupos de coches sin instancias | Se midieron cero llamadas para los grupos vacíos | Se dejó ese trabajo al motor |

<a id="fallos"></a>

## 8. Fallos y cómo reproducirlos

| Síntoma | Cómo buscarlo | Corrección o diagnóstico |
| --- | --- | --- |
| Chocas con aire junto a una tienda | Camina pegado a la pared en ambos sentidos | Regenerar colisión y volumen desde el mismo contorno corregido |
| El ladrillo pierde nitidez en el móvil | Comparar el tamaño de la misma textura al pasar por dos mallas | Reducir cada imagen compartida una sola vez. Algunas acababan a 256 px en lugar de 512 |
| Amanece con las sombras mal orientadas | Comparar día, noche y segundo día desde el mismo punto | Separar el vector del disco solar del que dirige la iluminación |
| Las farolas iluminan las paredes y el asfalto sigue negro | Mirar el suelo entre dos farolas y después una pared clara | Ajustar el aporte nocturno según la orientación y la oscuridad de la superficie |
| El pelo o la ropa desaparecen al girar la cámara | Rodear a un vecino y observar la cara a contraluz | Reservar la transparencia para pelo, cejas y pestañas. Mantener opacas piel y ropa |
| Tras una carga larga, Jugar parece no responder | Comparar el primer fotograma con el reloj de inicio | Revisar el orden de las marcas de tiempo antes de atribuirlo a la red |
| El personaje flota al entrar en la piscina | Bajar la rampa y comprobar la altura de los pies dentro del recinto | Aplicar la cota local también al personaje |
| Se ve una pieza suspendida sobre una fachada | Aislar el edificio y buscar conexiones con el suelo | El detector usa 3 cm de tolerancia. Revisar visualmente antes de corregir salientes intencionados |
| Una pared parpadea al mover la cámara | Rodear la esquina despacio y buscar dos superficies en el mismo plano | Eliminar las paredes catastrales duplicadas antes del dibujo |

### Dos pruebas que conviene repetir después de cada cambio

**Coche.** Recorre la misma curva en seco y con lluvia. El cambio del 29 de diciembre conserva la trayectoria en seco y reduce el agarre en mojado aproximadamente un 30 %. Al salir de la carretera, detén el coche en tierra y prueba la marcha atrás. Esa maniobra detectó un fallo que pasaba inadvertido en asfalto.

**Partida.** Sal durante una persecución y vuelve a entrar. En los capítulos 4 y 9 se retoma el paso anterior. En el sigilo del capítulo 7 se vuelve al inicio del paso. Si estabas conduciendo, reapareces junto al coche. La lógica de `src/real/partida.js` guarda el identificador de capítulo para que insertar otro en mitad de la historia no desplace las partidas anteriores.

<a id="otra"></a>

## 9. Cómo empezar otra localidad

Esta parte se puede seguir con herramientas públicas. Las dimensiones de la calle del ejercicio son ficticias. La última sección distingue los comandos que requieren acceso al proyecto completo.

[Recorrido](#recorrido) · [Cartografía](#cartografia) · [Ejercicio con Node.js](#ejemplo) · [Escena 3D](#escena) · [Pruebas](#pruebas) · [Mediciones](#medir) · [Ficha de entrega](#ficha) · [Comandos del juego](#comandos)

<a id="recorrido"></a>

### 9.1. Elegir el recorrido

En [Santa Olalla, Toledo](https://www.openstreetmap.org/search?query=Santa%20Olalla%2C%20Toledo%2C%20Espa%C3%B1a), empieza por una plaza y elige una manzana contigua. En tu localidad busca un lugar que conozcas bien. El mejor primer circuito tiene al menos una esquina cerrada, una puerta reconocible y una calle que cambie de anchura.

Marca cuatro puntos sobre un plano. Guarda una vista desde cada uno con la dirección de la mirada. Repite esas cuatro vistas cada vez que cambies una fachada. Es fácil arreglar la esquina que tienes delante y mover sin querer la pared de detrás.

| Punto | Pregunta que debe resolver |
| --- | --- |
| A · Plaza | ¿Reconoces la calle de salida desde el suelo? |
| B · Esquina | ¿Puedes girar sin bajar a la calzada? |
| C · Puerta | ¿Puedes acercarte al umbral y volver a salir? |
| D · Acera opuesta | ¿Las fachadas siguen alineadas cuando miras desde enfrente? |

<a id="cartografia"></a>

### 9.2. Conseguir una base cartográfica

#### Descargar la zona visible

Abre [Overpass Turbo](https://overpass-turbo.eu/), busca el municipio, acerca el mapa hasta ver unas pocas manzanas y ejecuta la consulta. La variable `{{bbox}}` toma los límites de la vista. Guarda el resultado en JSON junto con la fecha y una captura del recorte.

```overpass
[out:json][timeout:60];
(
  way["highway"]({{bbox}});
  way["building"]({{bbox}});
  relation["building"]({{bbox}});
  way["place"="square"]({{bbox}});
);
out geom;
```

Dibuja primero las líneas de calle. En los elementos de tipo `way` encontrarás puntos de latitud y longitud en `geometry`. En una relación, revisa la geometría de los miembros y distingue los anillos exteriores de los patios.

#### Contrastar una manzana

En la [cartografía INSPIRE del Catastro](https://www.catastro.hacienda.gob.es/webinspire/) busca la descarga municipal de edificios (BU). Comprueba el sistema de referencia del fichero antes de superponer las huellas a las calles. Si una esquina está desplazada, comprueba otras dos alejadas antes de modificar la geometría.

- Si todas se desplazan igual, revisa el origen, los ejes y el sistema de coordenadas.
- Si la desviación aumenta con la distancia, revisa las unidades y la escala.
- Si falla una sola finca, revisa sus partes y sus patios. Evita levantar dos veces el mismo edificio al combinar fuentes.

Conserva una ficha de procedencia por capa. Para OpenStreetMap incluye [© OpenStreetMap contributors y el enlace de atribución](https://www.openstreetmap.org/copyright). En los productos del Catastro anota la Dirección General del Catastro, el producto, la fecha y las transformaciones. Para fotografías y modelos conserva la licencia y el autor de cada recurso.

<a id="ejemplo"></a>

### 9.3. Dibujar la primera calle

#### El problema

Imagina una calle horizontal de 8 m de ancho con una acera de 2 m. El centro de la calle está a 22 m del borde superior del plano. El bordillo queda a 18 m y el límite de fachada, a 16 m. Una casa que llega hasta el metro 17 deja solo 1 m de paso.

#### Una prueba que puedes ejecutar

Guarda el bloque como `primera-calle.mjs`, ejecuta `node primera-calle.mjs` en la misma carpeta y abre `primera-calle.svg` en un navegador. Se necesita Node.js. El programa utiliza únicamente su biblioteca estándar y escribe el SVG en la carpeta actual.

```js
import { writeFileSync } from 'node:fs'
import assert from 'node:assert/strict'

const eje = 22, calzada = 8, acera = 2
const bordillo = eje - calzada / 2
const limite = bordillo - acera
const ajustar = frente => Math.min(frente, limite)
const frenteInicial = 17
const frenteFinal = ajustar(frenteInicial)

assert.equal(ajustar(17), 16)
assert.equal(ajustar(15), 15)
assert.ok(bordillo - frenteFinal >= acera)

function planta(x, frente, titulo) {
  return `<g transform="translate(${x} 0)">
    <text x="1" y="3" font-size="1.7">${titulo}</text>
    <rect y="${bordillo}" width="38" height="${calzada}" fill="#53616c"/>
    <rect y="${limite}" width="38" height="${acera}" fill="#e7c875"/>
    <rect x="5" y="5" width="27" height="${frente - 5}" fill="#ad573d"/>
    <path d="M0 ${limite} H38" stroke="#262b31" stroke-width=".2" stroke-dasharray=".6 .4"/>
    <text x="1" y="30" font-size="1.6">Paso libre de ${bordillo - frente} m</text>
  </g>`
}
const svg = `<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 84 33">
  <rect width="84" height="33" fill="#faf7ef"/>
  ${planta(2, frenteInicial, 'Antes')}
  ${planta(44, frenteFinal, 'Después')}
</svg>`
writeFileSync('primera-calle.svg', svg)
```

El plano muestra la calzada en gris, la acera en amarillo y la casa en teja. La línea discontinua marca hasta dónde puede llegar la fachada. A la izquierda queda un metro de paso y a la derecha quedan dos.

#### Tres cambios para entender el resultado

| Cambia | Resultado esperado | Qué compruebas |
| --- | --- | --- |
| `frenteInicial` a 15 | 3 m libres en ambas vistas | Una fachada que ya deja espacio debe quedarse donde está |
| `frenteInicial` a 16 | 2 m libres en ambas vistas | El caso exacto del límite |
| `frenteInicial` a 18 | De 0 a 2 m libres | El edificio llegaba al bordillo |

Este cálculo solo sirve para la cara superior de una calle horizontal. En una calle oblicua, mide la distancia perpendicular al tramo. En un cruce, comprueba las dos calles. Una arista larga puede invadir una curva aunque sus extremos queden fuera.

<a id="escena"></a>

### 9.4. Pasar del dibujo a una escena en 3D

1. **Fija las unidades.** Trabaja en metros. Elige un origen local, escribe qué eje apunta al norte y reserva un eje para la altura. Coloca dos marcas a diez metros y comprueba la distancia en el motor.
2. **Levanta un volumen sencillo.** Convierte el rectángulo de la casa en una planta y extrúyela. Usa un color plano hasta que hayas probado la esquina. En Three.js puedes empezar con [ExtrudeGeometry](https://threejs.org/docs/#api/en/geometries/ExtrudeGeometry).
3. **Añade la colisión.** Conserva el polígono corregido y úsalo para delimitar el espacio ocupado. Dibuja su borde en un color visible durante la prueba.
4. **Coloca una puerta.** Define un punto de llegada en la acera. Comprueba que se alcanza desde ambos lados sin entrar en el edificio.
5. **Añade un giro.** Prolonga la calle y crea otra perpendicular. Al ajustar la segunda fachada, conserva la continuidad de las paredes contiguas.
6. **Prueba la altura.** Inclina un tramo pequeño. Recorre la pendiente en ambos sentidos y mira dónde apoyan los pies. Deja los detalles del tejado para cuando el recorrido sea estable.

<a id="pruebas"></a>

### 9.5. Buscar errores a pie y en coche

Estos son casos de prueba para tu prototipo. Anota qué ocurre en tu versión antes de elegir una corrección.

| Si observas esto | Prueba de diagnóstico | Qué revisar primero |
| --- | --- | --- |
| El personaje se detiene antes de la pared | Oculta la fachada y muestra el contorno de colisión | Qué versión del polígono usa cada capa |
| Se puede entrar en la casa por la esquina | Acércate en diagonal y luego perpendicularmente | Uniones de segmentos y radio del personaje |
| Un patio aparece cubierto | Dibuja solo los anillos del edificio | Orientación de los huecos y asociación con su contorno |
| La ruta termina detrás de una pared | Camina los últimos metros desde la calle | Posición de la puerta y conexión con la acera |
| El coche corta la esquina | Repite el giro despacio y observa las ruedas traseras | Anchura del carril y radio de giro |
| Dos vías se cruzan en el plano pero el GPS no gira | Muestra los nodos de la red | Si comparten un nodo y están realmente a la misma altura |

Prueba una ruta a pie por un atajo y otra en coche por la calzada. Si ambas siguen siempre el mismo trayecto, revisa qué tipos de vía incluiste en cada red.

<a id="medir"></a>

### 9.6. Medir antes de ampliar el mapa

Haz una vuelta con la caché vacía, otra con los recursos cargados y una tercera en sentido contrario. Mantén el mismo punto de salida, la resolución y la hora del juego. Compara los tiempos por fotograma y las pausas largas junto con la memoria. Una media de FPS puede ocultar un parón justo al doblar la esquina.

| Ensayo | Hipótesis | Señal que conviene vigilar |
| --- | --- | --- |
| Una manzana frente a cuatro | La mayor parte del coste queda fuera de cámara | Llamadas de dibujo y triángulos desde la misma esquina |
| Texturas originales frente a reducidas | Se puede ahorrar memoria sin perder legibilidad | Memoria de texturas y lectura de un rótulo a igual distancia |
| Cargar y soltar una zona varias veces | Los recursos dejan de ocupar memoria al alejarse | Memoria al final de cada vuelta y pausas al regresar |
| Repetir en un teléfono | El navegador de escritorio oculta un problema del móvil | Tiempo de carga, picos por fotograma y cierres de pestaña |

Si pruebas una mejora y empeora el recorrido, conserva la medición y explica por qué la retiraste. Esa anotación es especialmente útil para quien empiece el siguiente pueblo.

<a id="ficha"></a>

### 9.7. Documentar otra localidad

Copia esta ficha para cada cambio que quieras que otra persona pueda repetir.

- **Lugar y recorrido.** Municipio, punto de salida, destino y sentido de la marcha.
- **Datos.** Fuente, fecha, licencia, sistema de referencia y límites del recorte.
- **Problema.** Qué se ve y desde qué posición se puede reproducir.
- **Prueba.** Dispositivo, navegador, resolución, modo de transporte y estado de la caché.
- **Resultado.** Dos capturas con el mismo encuadre y una medida antes y después.
- **Decisión.** Qué conservaste, qué descartaste y qué falta probar.

<a id="comandos"></a>

### 9.8. Órdenes del proyecto original

Estas órdenes sirven a quien tenga el proyecto completo. Requieren los scripts, los datos y las dependencias del juego. Para regenerar el mapa hay que colocar los GML de edificios y partes del municipio en `data/catastro/x/`. La descarga de OSM actualiza la copia local. Conserva los originales si necesitas reproducir una versión anterior.

```bash
node tools/fetch-osm.mjs
node tools/catastro.mjs
node tools/buildings3d.mjs
node tools/build-map.mjs
node --test tests/raster.test.js tests/zonas.test.mjs tests/ruta.test.mjs tests/fusion.test.mjs tests/quality.test.mjs
python3 tools/serve.py 8765
```

Abre `http://localhost:8765/game.html`. Para comparar el mismo encuadre se pueden añadir estos parámetros.

| Parámetro | Comprobación |
| --- | --- |
| `?calidad=ligera` y `?calidad=pro` | Cambiar el perfil en el mismo ordenador |
| `?luz=antes` y `?luz=despues` | Comparar la iluminación con el conmutador de la escena |
| `?luz=despues&noche=1` | Revisar el pórtico de San Julián y las zonas entre farolas |
| `?capitulo=7` | Probar otro inicio sin leer ni sobrescribir la partida habitual |
| `?relieve=1` | Activar la prueba de relieve cuando esté disponible el fichero del terreno |

Al terminar de mover edificios o farolas, vuelve a calcular la luz. Si cambias texturas o iglesias, vuelve a generar también los recursos ligeros. Estas tareas se ejecutan por separado y requieren las herramientas de preparación de recursos del proyecto.

```bash
node tools/luz/calcular.mjs --tmp=../luz-tmp
node tools/aligerar.mjs
node tools/flotantes.mjs
```

<a id="pendientes"></a>

## 10. Qué queda por comprobar

- Repetir el recorrido en un iPhone y un Android físicos. Medir el tiempo por fotograma y sus picos al cargar una zona y al actualizar las sombras. Comparar varias vueltas para detectar crecimiento de memoria y comprobar si sube la temperatura.
- Escuchar en altavoz y auriculares el paso entre marcha atrás, aceleración y frenada. Los ensayos de sonido de la última revisión fueron numéricos.
- Revisar los casos en que el detector de piezas sueltas encuentra huecos visibles, especialmente la marquesina y los remates del Ayuntamiento. Una detección geométrica por sí sola no indica cuánto se ve desde la calle.
- Probar la unión entre el relieve general y los desniveles hechos a mano en tramos como plaza–parque municipal y San Julián–arroyo.
- Para reutilizar el generador, separar los límites, el huso, los nombres de archivo del municipio y las excepciones de cada calle. Cambiar solo el rectángulo deja activas las correcciones de Santa Olalla.

<a id="fuentes"></a>

## 11. Referencias y comprobaciones

**Antecedente.** [Guía de Palma](https://github.com/NicoRuedaA/open-city/blob/main/docs/aprendizaje/palma.md) y [carpeta de aprendizaje de Open City](https://github.com/NicoRuedaA/open-city/tree/main/docs/aprendizaje). Palma está hecha con Rust y Bevy. Para comparar otras formas de incorporar mapas, consulta también [Murcia](https://github.com/NicoRuedaA/open-city/blob/main/docs/aprendizaje/murcia.md) y [Santander](https://github.com/NicoRuedaA/open-city/blob/main/docs/aprendizaje/santander.md).

**Comprobación de esta edición.** Se ejecutaron 29 pruebas de proyección y rasterizado, zonas, rutas, fusión y perfiles de calidad con Node.js 24. En una comprobación adicional se tomó el primer punto de cada línea de tipo calle que quedaba entre 50 y 900 m de la salida de ensayo (X = 1.363,27 m, Z = 975,97 m). El GPS encontró ruta para los 180 casos. La mayor relación entre recorrido y distancia en línea recta fue de 2,72 a 1. La muestra no cubre todas las puertas, sentidos de circulación o barreras físicas.

**Fuentes del proyecto.** Los parámetros proceden de las herramientas de construcción del mapa y de los módulos `ruta.js`, `quality.js`, `zonas.js`, `zonas-data.js` y `luz.js` de `src/real/`. Las comparaciones históricas proceden de `docs/rendimiento.md`, `docs/luz.md` y de los cambios 35, 37, 63, 64, 65 y 70. Las cifras de estas comparaciones no se han vuelto a medir para esta edición.

**Datos y recursos.** [Atribución de OpenStreetMap](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/) · [Catastro INSPIRE](https://www.catastro.hacienda.gob.es/webinspire/) · [Modelos digitales del terreno del CNIG](https://centrodedescargas.cnig.es/CentroDescargas/modelos-digitales-elevaciones) · [Three.js](https://threejs.org/).
