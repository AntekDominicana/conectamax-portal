# Conecta Max — Portal

Interfaz (portal embebido) de **Conecta Max** para decodificadores MAG de Infomir. Esta carpeta es la **versión compilada y minificada** que carga el STB desde una URL.

Se genera a partir de los fuentes del proyecto principal (`embedded_portal/default_sources`) con el script `release.js`.

## Uso

1. Sirve esta carpeta desde una URL que el STB pueda alcanzar, por ejemplo:
   ```
   https://antekdominicana.github.io/conectamax-portal/index.html
   ```
2. En el STB, configura esa dirección como URL del portal.

La lista de canales se carga desde una lista M3U/M3U8 definida en `public/config.js`, en la clave `url.channelsM3u8`.

## Contenido

- `index.html`, `services.html`, `rules.js`: puntos de entrada del portal.
- `public/`: páginas, estilos, imágenes y scripts minificados de la interfaz.
- `system/`: utilidades y pantallas del sistema (salvapantallas, ajustes, actualizador).

## Regenerar la versión compilada

Desde el repositorio principal, en `embedded_portal/tools`:

```bash
npm install
node release.js -s "../default_sources" -d "../default_mini"
```

> `release.js` borra el directorio de destino antes de generar la compilación.

## Créditos y licencia

La interfaz parte del MAG Software Portal y de los componentes de Infomir. Revisa las licencias del proyecto original antes de redistribuir.
