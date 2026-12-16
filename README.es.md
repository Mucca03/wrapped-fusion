# Wrapped Fusión

[English](README.md) · **Español**

Un resumen musical —privado y 100 % offline— generado desde el historial de escuchas de **Navidrome** y empaquetado en un único archivo HTML.

![Portada del Wrapped](docs/cover.jpg)

> Las capturas usan el historial real del autor para mostrar el funcionamiento.

## Qué incluye

- **10 secciones**: resumen, canciones, artistas, álbumes, hábitos, madrugada, descubrimientos, géneros, biblioteca y tarjeta para compartir.
- **Selector de período** por año y por mes.
- **Reproductor** con fragmentos de 10 segundos, onda real de cada fragmento y controles de reproducción.
- **Calendario de escuchas**: cada día con actividad abre el detalle y permite buscar dentro de ese día.
- **Rankings interactivos** de artistas y álbumes, con sus canciones top y evolución por mes.
- **Modo historia** a pantalla completa con teclado y gestos.
- **Tarjeta PNG 1080 × 1920** generada en el navegador para descargar.
- **Diseño adaptable** de 320 px a escritorio, con modo de movimiento reducido, RTL y navegación por teclado.
- **Sin conexión**: CSS, JavaScript, portadas, audio y datos van dentro del mismo archivo.

## En movimiento

![El vinilo gira con la reproducción](docs/vinyl.gif)

![Recorrido por las secciones](docs/tour.gif)

## Capturas

| Calendario y búsqueda por día | Ranking de canciones |
| --- | --- |
| ![Calendario](docs/calendar-day.jpg) | ![Canciones](docs/songs.jpg) |

| Tarjeta para compartir | En el celular |
| --- | --- |
| ![Tarjeta](docs/share-card.jpg) | ![Móvil](docs/mobile.jpg) |

## Cómo funciona

1. Lee **en modo solo lectura** la base de datos de Navidrome (`navidrome.db`): escuchas, pistas, álbumes, artistas, géneros y favoritos.
2. Agrupa el historial por año y por mes y calcula los totales, rankings, rachas, horas y descubrimientos.
3. Extrae con **ffmpeg** un fragmento de 10 segundos de las canciones destacadas y dibuja su onda.
4. Reduce las portadas con **Pillow** para aligerar la página.
5. Sustituye los datos en la plantilla y escribe un HTML autocontenido, con permisos `0600`.

La página no hace peticiones externas: la política CSP permite solo `data:` e inline.

## Requisitos

- Linux (usa `xdg-user-dir` para encontrar el Escritorio).
- Python 3.11 o superior.
- `ffmpeg` en el `PATH`.
- `Pillow` y `mutagen`.
- Una base de datos de Navidrome con escuchas registradas.

## Uso

```bash
chmod +x generar-wrapped
./generar-wrapped
```

Por defecto escribe `Wrapped - Fusión.html` en el Escritorio. Opciones:

| Opción | Descripción |
| --- | --- |
| `--user` | Usuario de Navidrome (`NAVIDROME_USER`). |
| `--db` | Ruta a `navidrome.db` (`NAVIDROME_DB`). |
| `--library` | Raíz de la biblioteca musical (`NAVIDROME_LIBRARY`). |
| `--spotify` | JSON de importaciones de Spotify, opcional (`WRAPPED_SPOTIFY`). |
| `--dest` | Carpeta de salida; por defecto, el Escritorio. |

Ejemplo:

```bash
./generar-wrapped \
  --user mi_usuario \
  --db ~/navidrome/data/navidrome.db \
  --library ~/Música \
  --dest ~/Escritorio
```

También valen las variables de entorno, útil para un `cron` o un servicio:

```bash
NAVIDROME_USER=mi_usuario NAVIDROME_DB=~/navidrome/data/navidrome.db ./generar-wrapped
```

El script solo sobrescribe archivos que llevan su marca de propietario en las primeras líneas.

## Estructura

```text
generar-wrapped     Generador completo (datos + plantilla + estilos + lógica)
docs/               Capturas y GIFs usados en ambos README
README.md           README en inglés
README.es.md        README en español
LICENSE             MIT
THIRD-PARTY.md      Atribuciones y licencias de terceros
```

## Privacidad y derechos

El HTML generado contiene el historial de escucha, las portadas y fragmentos de audio de las canciones. No se versiona en este repositorio: `.gitignore` excluye los HTML, las bases de datos y los archivos de audio.

Las portadas y los fragmentos pertenecen a sus respectivos titulares y se usan aquí únicamente como demostración local. Si publicas tu propia versión, revisa antes qué datos y qué material quieres exponer.

## Licencia

Código bajo [MIT](LICENSE). Atribuciones de ideas y paletas en [THIRD-PARTY.md](THIRD-PARTY.md).
