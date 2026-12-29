# Santa Olalla · Cómo construir una primera manzana en 3D

Guía práctica para empezar un pueblo en el navegador. Inspirada en el [cuaderno de Palma de Open City](https://github.com/NicoRuedaA/open-city/blob/main/docs/aprendizaje/palma.md).

El objetivo del ejercicio es dar la vuelta a una manzana, llegar a una puerta y regresar a la plaza por la acera de enfrente. Usaremos una calle ficticia para que puedas reproducir todas las comprobaciones sin descargar el juego. Las medidas del ejemplo son didácticas.

## Índice

1. [Elegir el recorrido](#recorrido)
2. [Conseguir una base cartográfica](#cartografia)
3. [Dibujar la primera calle](#ejemplo)
4. [Pasar del dibujo a una escena en 3D](#escena)
5. [Buscar errores a pie y en coche](#pruebas)
6. [Medir antes de ampliar el mapa](#medir)
7. [Documentar otra localidad](#ficha)

<a id="recorrido"></a>

## 1. Elegir el recorrido

En [Santa Olalla, Toledo](https://www.openstreetmap.org/search?query=Santa%20Olalla%2C%20Toledo%2C%20Espa%C3%B1a), empieza por una plaza y elige una manzana contigua. En tu localidad busca un lugar que conozcas bien. El mejor primer circuito tiene al menos una esquina cerrada, una puerta reconocible y una calle que cambie de anchura.

Marca cuatro puntos sobre un plano. Guarda una vista desde cada uno con la dirección de la mirada. Repite esas cuatro vistas cada vez que cambies una fachada. Es fácil arreglar la esquina que tienes delante y mover sin querer la pared de detrás.

| Punto | Pregunta que debe resolver |
| --- | --- |
| A · Plaza | ¿Reconoces la calle de salida desde el suelo? |
| B · Esquina | ¿Puedes girar sin bajar a la calzada? |
| C · Puerta | ¿Puedes acercarte al umbral y volver a salir? |
| D · Acera opuesta | ¿Las fachadas siguen alineadas cuando miras desde enfrente? |

<a id="cartografia"></a>

## 2. Conseguir una base cartográfica

### Descargar la zona visible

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

### Contrastar una manzana

En la [cartografía INSPIRE del Catastro](https://www.catastro.hacienda.gob.es/webinspire/) busca la descarga municipal de edificios (BU). Comprueba el sistema de referencia del fichero antes de superponer las huellas a las calles. Si una esquina está desplazada, comprueba otras dos alejadas antes de modificar la geometría.

- Si todas se desplazan igual, revisa el origen, los ejes y el sistema de coordenadas.
- Si la desviación aumenta con la distancia, revisa las unidades y la escala.
- Si falla una sola finca, revisa sus partes y sus patios. Evita levantar dos veces el mismo edificio al combinar fuentes.

Conserva una ficha de procedencia por capa. Para OpenStreetMap incluye [© OpenStreetMap contributors y el enlace de atribución](https://www.openstreetmap.org/copyright). En los productos del Catastro anota la Dirección General del Catastro, el producto, la fecha y las transformaciones. Para fotografías y modelos conserva la licencia y el autor de cada recurso.

<a id="ejemplo"></a>

## 3. Dibujar la primera calle

### El problema

Imagina una calle horizontal de 8 m de ancho con una acera de 2 m. El centro de la calle está a 22 m del borde superior del plano. El bordillo queda a 18 m y el límite de fachada, a 16 m. Una casa que llega hasta el metro 17 deja solo 1 m de paso.

### Una prueba que puedes ejecutar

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

### Tres cambios para entender el resultado

| Cambia | Resultado esperado | Qué compruebas |
| --- | --- | --- |
| `frenteInicial` a 15 | 3 m libres en ambas vistas | Una fachada que ya deja espacio debe quedarse donde está |
| `frenteInicial` a 16 | 2 m libres en ambas vistas | El caso exacto del límite |
| `frenteInicial` a 18 | De 0 a 2 m libres | El edificio llegaba al bordillo |

Este cálculo solo sirve para la cara superior de una calle horizontal. En una calle oblicua, mide la distancia perpendicular al tramo. En un cruce, comprueba las dos calles. Una arista larga puede invadir una curva aunque sus extremos queden fuera.

<a id="escena"></a>

## 4. Pasar del dibujo a una escena en 3D

1. **Fija las unidades.** Trabaja en metros. Elige un origen local, escribe qué eje apunta al norte y reserva un eje para la altura. Coloca dos marcas a diez metros y comprueba la distancia en el motor.
2. **Levanta un volumen sencillo.** Convierte el rectángulo de la casa en una planta y extrúyela. Usa un color plano hasta que hayas probado la esquina. En Three.js puedes empezar con [ExtrudeGeometry](https://threejs.org/docs/#api/en/geometries/ExtrudeGeometry).
3. **Añade la colisión.** Conserva el polígono corregido y úsalo para delimitar el espacio ocupado. Dibuja su borde en un color visible durante la prueba.
4. **Coloca una puerta.** Define un punto de llegada en la acera. Comprueba que se alcanza desde ambos lados sin entrar en el edificio.
5. **Añade un giro.** Prolonga la calle y crea otra perpendicular. Al ajustar la segunda fachada, conserva la continuidad de las paredes contiguas.
6. **Prueba la altura.** Inclina un tramo pequeño. Recorre la pendiente en ambos sentidos y mira dónde apoyan los pies. Deja los detalles del tejado para cuando el recorrido sea estable.

<a id="pruebas"></a>

## 5. Buscar errores a pie y en coche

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

## 6. Medir antes de ampliar el mapa

Haz una vuelta con la caché vacía, otra con los recursos cargados y una tercera en sentido contrario. Mantén el mismo punto de salida, la resolución y la hora del juego. Compara los tiempos por fotograma y las pausas largas junto con la memoria. Una media de FPS puede ocultar un parón justo al doblar la esquina.

| Ensayo | Hipótesis | Señal que conviene vigilar |
| --- | --- | --- |
| Una manzana frente a cuatro | La mayor parte del coste queda fuera de cámara | Llamadas de dibujo y triángulos desde la misma esquina |
| Texturas originales frente a reducidas | Se puede ahorrar memoria sin perder legibilidad | Memoria de texturas y lectura de un rótulo a igual distancia |
| Cargar y soltar una zona varias veces | Los recursos dejan de ocupar memoria al alejarse | Memoria al final de cada vuelta y pausas al regresar |
| Repetir en un teléfono | El navegador de escritorio oculta un problema del móvil | Tiempo de carga, picos por fotograma y cierres de pestaña |

Si pruebas una mejora y empeora el recorrido, conserva la medición y explica por qué la retiraste. Esa anotación es especialmente útil para quien empiece el siguiente pueblo.

<a id="ficha"></a>

## 7. Documentar otra localidad

Copia esta ficha para cada cambio que quieras que otra persona pueda repetir.

- **Lugar y recorrido.** Municipio, punto de salida, destino y sentido de la marcha.
- **Datos.** Fuente, fecha, licencia, sistema de referencia y límites del recorte.
- **Problema.** Qué se ve y desde qué posición se puede reproducir.
- **Prueba.** Dispositivo, navegador, resolución, modo de transporte y estado de la caché.
- **Resultado.** Dos capturas con el mismo encuadre y una medida antes y después.
- **Decisión.** Qué conservaste, qué descartaste y qué falta probar.

Para comparar enfoques, consulta también las experiencias de [Palma](https://github.com/NicoRuedaA/open-city/blob/main/docs/aprendizaje/palma.md), [Murcia](https://github.com/NicoRuedaA/open-city/blob/main/docs/aprendizaje/murcia.md) y [Santander](https://github.com/NicoRuedaA/open-city/blob/main/docs/aprendizaje/santander.md) en Open City.
