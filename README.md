# hq

**v1.9.1** · Página de inicio personal y base de operaciones · Colección *Alchemy of Meaning (Alquimia del Significado)*

![hq en una pantalla 1080p](docs/capturas/01-tablero-1080p.png)

## Español

hq es una página de inicio privada para el navegador y el teléfono. Reúne en un solo lugar los accesos a tus sitios y herramientas, la hora en varias ciudades, el cielo y el clima del lugar donde estás, noticias, una ventana de imágenes y música procedural para concentrarse. Vive en tu propio hosting con PHP y está protegida con contraseña.

### Qué hace

- **Tablero sin scroll en escritorio.** En una pantalla horizontal (laptop, 1080p, 4K) todo se acomoda en columnas y se ajusta a la pantalla; en el teléfono se ve en una sola columna con su propio orden.
- **Accesos en módulos.** Se agregan arrastrando el ícono de la barra de direcciones, pegando una dirección o con el botón «+ hq» de la barra de favoritos. hq lee el título y el ícono del sitio.
- **Modos (pestañas).** Completo, Enfoque, Calma, Productividad, Fulgor, Natulyric o los que guardes: cada uno recuerda qué bloques se ven y en qué orden.
- **Productividad.** Un pomodoro (25 · 5 · 25 · 5 · 25 · 5 · 25 · 15) que se teje como un tapete, con tu intención del momento, campanas que suben al volver al trabajo y bajan al descansar, y música que acompaña el enfoque y baja en las pausas. Se sincroniza entre la computadora y el teléfono.
- **Fulgor.** El fondo se vuelve el mapa de los rayos que están cayendo, con un minuto de retraso, tomado de [Fulgor](https://github.com/loquellega/fulgor) y de los satélites GOES de NOAA. La ventana «tormentas» dice cuántos rayos hay cerca de ti, a qué distancia cayó el más cercano y hacia dónde se mueve la actividad.
- **Cielo y ambiente en vivo.** Amanecer, ocaso, luna, calidad del aire, índice UV, viento y mareas. El fondo animado cambia con la hora real del sol, el clima y el aire.
- **Ventana de imágenes.** Fotos de la NASA y obras de dominio público del Art Institute of Chicago y del Cleveland Museum of Art, elegidas según el cielo de ese momento.
- **Noticias.** Euronews, México y tu ciudad, más cualquier RSS que agregues.
- **Natulyric.** Un mundo sonoro naturalista: los habitantes son las especies observadas en [iNaturalist](https://www.inaturalist.org) en la zona que elijas (30 km a tu alrededor, Xochimilco, la Huasteca, Baja California Sur, Loreto, Cuatro Ciénegas o cualquier lugar que busques), en esta temporada. Cada especie tiene una voz sintetizada según su tipo y canta cuando le toca por la hora del sol y el clima de ese lugar. Tiene su propia pestaña: el mapa de la zona ocupa el fondo y quien canta se ilumina; la ventana lleva los niveles y una bitácora.
- **Sonido.** Música procedural generada en el navegador (modos Enfoque, Cáustika, Endeles, Fulgor, que suena con las tormentas reales, y Natulyric), con el mood tomado del clima, dados para cambiar la armonía, sonoridades guardadas y radio en internet.
- **Sincronización.** Accesos, módulos, modos y sonoridades se guardan en tu servidor y se ven igual en todos tus dispositivos.

### Instalación

1. Sube la carpeta a tu hosting (PHP 7.4 o más), por ejemplo `tudominio.com/hq/`.
2. Abre esa dirección y crea la contraseña. Hazlo en cuanto la subas: quien entre primero la define.
3. Incluye `mapa-rayos.json` (el mapa del pestaña Fulgor). La carpeta `datos/` debe poder escribirse. Ahí quedan la contraseña cifrada y tus accesos; no se sube al repositorio.
4. Pon la dirección como página de inicio de tu navegador.

La guía completa, con atajos de teclado y el historial de versiones, está en [LEEME.txt](LEEME.txt).

### Interfaz

Sigue el estilo **Alchemy of Meaning UI v1**: fondo negro, ventanas pequeñas con barra de título, líneas de 1 px, Inter 12 px y el verde solo para lo vivo (lo que suena, lo activo, el progreso). `h` oculta la interfaz y deja solo el cielo; en el menú «···» hay un contraste alto.

| Productividad | Fulgor |
|---|---|
| ![productividad](docs/capturas/08-productividad.png) | ![paisaje](docs/capturas/09-paisaje.png) |

| Solo rayos (`h`) | Fulgor en el teléfono |
|---|---|
| ![solo rayos](docs/capturas/10-paisaje-solo-rayos.png) | ![paisaje en el teléfono](docs/capturas/11-paisaje-telefono.png) |

| Natulyric en Calma | Natulyric en Loreto | De noche |
|---|---|---|
| ![calma con natulyric](docs/capturas/12-calma-natulyric.png) | ![natulyric en loreto](docs/capturas/13-natulyric-loreto.png) | ![natulyric de noche](docs/capturas/14-natulyric-noche.png) |

![pestaña natulyric](docs/capturas/15-pestana-natulyric.png)

| Teléfono | Sonido | Radio |
|---|---|---|
| ![teléfono](docs/capturas/02-telefono.png) | ![sonido](docs/capturas/03-sonido.png) | ![radio](docs/capturas/06-radio.png) |

| Editar | Agregar sitio | Acceso |
|---|---|---|
| ![editar](docs/capturas/04-editar.png) | ![agregar sitio](docs/capturas/05-agregar-sitio.png) | ![acceso](docs/capturas/00-acceso.png) |

Las capturas usan datos de ejemplo: la imagen de la ventana es abstracta, los titulares son de prueba, los rayos de Fulgor son tormentas simuladas con el formato de los archivos de NOAA y las especies de Natulyric son una lista de prueba con nombres reales y conteos inventados.

## English

hq is a private start page for the browser and the phone. It brings together shortcuts to your sites and tools, clocks for several cities, the sky and weather where you are, news, an image window and procedural focus music. It runs on your own PHP hosting behind a password.

### Features

- **Scroll-free dashboard on desktop.** On a landscape screen (laptop, 1080p, 4K) everything fits in columns and scales to the screen; on a phone it becomes a single column with its own order.
- **Shortcut modules.** Add sites by dragging the address-bar icon, pasting a URL or using the «+ hq» bookmarklet. hq reads each site's title and icon.
- **Modes (tabs).** Completo, Enfoque, Calma, Productividad, Fulgor, Natulyric or your own: each remembers which blocks are shown and in what order.
- **Productividad.** A pomodoro (25 · 5 · 25 · 5 · 25 · 5 · 25 · 15) woven like a doily, with your current intention, bells that rise when work resumes and fall at breaks, and music that follows the focus and dips during breaks. Synced between computer and phone.
- **Fulgor.** The background becomes a live map of lightning strikes, about a minute behind real time, from [Fulgor](https://github.com/loquellega/fulgor) and NOAA's GOES satellites. The «tormentas» window shows how many strikes are near you, how far the closest one was and where the activity is heading.
- **Live sky and environment.** Sunrise, sunset, moon, air quality, UV index, wind and tides. The animated background follows the real sun, weather and air.
- **Image window.** NASA photos and public-domain works from the Art Institute of Chicago and the Cleveland Museum of Art, chosen to match the current sky.
- **News.** Euronews, Mexico and your city, plus any RSS feed you add.
- **Natulyric.** A naturalist sound world: its inhabitants are the species observed on [iNaturalist](https://www.inaturalist.org) in the zone you choose (30 km around you, Xochimilco, the Huasteca, Baja California Sur, Loreto, Cuatro Ciénegas or any place you search), this season. Each species gets a synthesized voice by its kind and sings when the sun and weather of that place say so. It has its own tab: the zone map fills the background and whoever sings lights up; the window holds the levels and a log.
- **Sound.** Procedural music generated in the browser (Enfoque, Cáustika, Endeles, Fulgor, which plays with real storms, and Natulyric), with its mood taken from the weather, dice to re-roll the harmony, saved presets and internet radio.
- **Sync.** Shortcuts, modules, modes and presets are stored on your server and shared across devices.

### Install

1. Upload the folder to your hosting (PHP 7.4+), e.g. `yourdomain.com/hq/`.
2. Open it and create the password right away: whoever opens it first sets it.
3. Include `mapa-rayos.json` (the Fulgor map). The `datos/` folder must be writable. It holds the hashed password and your shortcuts and is never committed.
4. Set the address as your browser's home page.

The full guide (in Spanish), with keyboard shortcuts and the changelog, is in [LEEME.txt](LEEME.txt).

### Interface

It follows **Alchemy of Meaning UI v1**: black background, small windows with title bars, 1 px lines, Inter 12 px, and green only for what is live (playing, active, progress). Press `h` to hide the interface and leave only the sky; a high-contrast option is in the «···» menu.

The screenshots use sample data: the window image is abstract, the headlines are placeholders, the Fulgor strikes are simulated storms in NOAA's file format and the Natulyric species are a test list with real names and invented counts.

## Créditos · Credits

Diseño, investigación y desarrollo · Design, research and development: **Héctor Cruz Juárez** — https://hectorcruz.com.mx

Colección *Alchemy of Meaning (Alquimia del Significado)*.

Datos · Data: Open-Meteo (CC BY 4.0), Copernicus CAMS, NASA, Art Institute of Chicago, Cleveland Museum of Art (CC0), Euronews, Google News, Radio Browser, Waze, NOAA GOES GLM (dominio público · public domain), iNaturalist (observaciones de su comunidad · community observations; en Natulyric los cantos son síntesis, no grabaciones · Natulyric voices are synthesized, not recordings).

Rayos · Lightning: integración de [Fulgor](https://github.com/loquellega/fulgor); lector NetCDF [h5wasm](https://github.com/usnistgov/h5wasm); fronteras · borders: Natural Earth vía · via world-atlas (dominio público · public domain).

## Licencia · License

GPL-3.0-or-later. Ver · See [LICENSE](LICENSE).
