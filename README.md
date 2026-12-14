# Año a Año

App web compañera para juegos de cartas musicales de línea de tiempo.

- Escanea el QR de una carta (cámara en vivo o foto) y reproduce un fragmento de 15 s dentro de la app.
- Reconoce las cartas de 19 ediciones de Hitster (datos: [songseeker-hitster-playlists](https://github.com/andygruber/songseeker-hitster-playlists), MIT).
- Pool de 4 canciones por año de 1900 a 2025 fuera del repertorio de esas ediciones, más el top 20 Billboard Year-End 2010–2025.
- Agrega tus canciones e imprime cartas nuevas a doble cara.

No está afiliada a Hitster, Jumbo ni Billboard.

## Publicar
Es una página estática: activa GitHub Pages (Settings → Pages → rama `main`, carpeta `/`).

## Archivos
- `index.html`: la app
- `data/hitster.json`: cartas originales → canción y video de YouTube
- `data/pool.json`, `data/billboard.json`: canciones nuevas
- `lib/`: jsQR (Apache-2.0) y qrcode-generator (MIT)
