# Opexai — Plan de contenido

Página web con el calendario de contenido vigente de Opexai (Agencia ERRE).

- `index.html` — portada con la lista de quincenas.
- `diciembre-q2.html` — segunda quincena de diciembre 2026 (Semana 19 y 20).
- `diciembre-q1.html` — primera quincena de diciembre 2026 (Semana 17 y 18).
- `assets/img/`, `assets/video/` — piezas finales (jpg 1080px) y reels.

## Actualizar la quincena

`build_diciembre.py` tiene el contenido del itinerario (copy, guion, fechas) y lee las piezas finales desde `_Contenido/2026/diciembre/`. Genera la página de la quincena, la portada y el itinerario maestro con notas internas (`_Contenido/2026/diciembre/itinerario_s17_18.html`).

```
python3 build_diciembre.py
```

Si el reel ya está, se deja en la carpeta de la quincena (o en la de Instagram) y se vuelve a correr: lo copia a `assets/video/` y reemplaza el guion por el video.

Para una quincena nueva: duplicar el script con el contenido nuevo, agregar su tarjeta en la portada y publicar.
