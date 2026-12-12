# Técnica de edición

## §1 Instalar el motor (una vez)
- Bajar /editar-reel de github.com/nicolebrener/editar-reel. Leer `scripts/setup.py` y lo que descarga antes de correrlo.
- Instalarlo en `~/.claude/skills/editar-reel` y correr el setup. Pide ffmpeg, Node 22 o más y Python 3.10 a 3.13.
- Transcribe con Whisper en la compu y renderiza con HyperFrames: no hace falta ninguna cuenta extra.

## §2 La marca del cliente en el motor
**Letras (una vez, y de nuevo después de cada actualización del motor).**
- Bajar las letras de `marca.md` (por npm con `@fontsource/<letra>`) y pasar los woff2 a TTF con fonttools, a `assets/fonts` del motor.
- En `scripts/build.py`, sumar cada letra al diccionario `FONTS` con su `family`, `weight`, `ratio` (empezar en 0.60 para una sin serifa gruesa y en 0.46 para una con serifa) y `ls`, y su `@font-face` junto a los demás. Guardar el cambio como `marca-<cliente>.patch` para volver a aplicarlo.
- Verificar con `HF lint` y una hoja de capturas: si una palabra larga se sale, bajar el `ratio`.

**`config.json`.** `name`: nombre del cliente. `instagram`: su usuario. `clipsDir`: su carpeta de crudos (subcarpetas Reels, Anuncios, Frases y YouTube). `colors.caption`: el color de texto de `marca.md`. `colors.accents`: su color de acento. `whisperModel`: `medium`. `language`: `es`.

**`reel.json`, siempre.**
- `captions`: `style` clean, `font` su letra principal, `emphFont` su letra de acento, `size` 72, `emphSize` 130, `color` y `emphColor` de `marca.md`, `case` asis, `emphCase` asis, `shadow` soft, `anim` soft, `y` 1220.
- Títulos detrás de la cabeza: uno por sección, entre 300 y 1250 px.
- `sfx.gain`: 0.
- `grade`: `calido` con `gradeAmount` 0.3. Nunca `cine` ni `film`.
- Punch-in alternado 1.0 / 1.12 en el EDL. `autoZoom` solo en la palabra que da vuelta la frase.
- Listas: `scene` checklist; lo que se tilda en verde y lo que se tacha en rojo (tonos de `marca.md` si los tiene).

**Castellano.** El motor trae una regla que pasa a voseo lo que Whisper escucha. Si `voz.md` dice tú, desactivarla: los subtítulos dicen lo que la persona dijo.

**Entrega.** El render 4K es el que se sube; la copia `-celu` es para revisar.

## §3 Saber qué dice (sin escuchar el audio)
- Con `.srt`: usar sus tiempos palabra por palabra.
- Sin `.srt` y con subtítulos pegados: sacar tiras de la franja de subtítulos a 4 fps con `drawtext` de tiempo, en mosaico, y leerlas.
- Siempre: `silencedetect` (−33 dB, 0,18 s) para cortar en pausas y `select=gt(scene,0.3)` para ver los cortes de cámara.

## §4 Base de video con ffmpeg
- Un archivo por toma, nunca un solo filtro gigante (se queda sin memoria).
- Por toma: `-ss` del video y `-ss` del audio por separado, recorte 9:16 centrado en la persona, `scale=1080:1920:flags=lanczos`, corrección `eq=contrast=1.05:saturation=1.08:gamma=0.985,colorbalance=rm=0.02:bm=-0.02,vignette=a=PI/7`.
- Audio: fundidos de 10 ms en cada borde; al unir, `loudnorm=I=-14:TP=-1.5`.
- Unir con el concat demuxer y `-c:v copy`.
- Tomas de apoyo de 0,8 a 1,5 s cuando la persona nombra algo que se puede ver, con su voz encima. Verificar primer y último cuadro de cada toma.

## §5 Gráfica y montaje (Python + PIL, cuadro por cuadro, por tubería de ffmpeg)
- Acercamiento lento de 4 % por toma.
- Si el crudo trae subtítulos o logos pegados: difuminar esa franja con máscara suave.
- Subtítulos de 72 px con la palabra activa marcada; nada menor a 46 px; zona libre de 270 px arriba y 670 px abajo; la cara siempre libre.
- Placa final de 2,5 s con el llamado.
- Render final: `-preset veryfast -crf 16 -movflags +faststart`.

## §6 Video largo de YouTube y sus recortes
- **Saber qué dice:** Whisper small para ubicar todo el video y medium para los tramos que se cortan.
- **El largo, 16:9, con ffmpeg** (el motor solo hace vertical): cortar errores y repeticiones (vale la última toma completa); cortar silencios de más de 0,5 s; alternar plano normal y acercado 12 % en cada salto; título de cada tramo 2 s en el tercio inferior; color cálido y voz a −14 LUFS; exportar 1920 × 1080 (H.264, CRF 18) con un `.txt` al lado: capítulos («00:00 Título») y tres títulos de 60 caracteres o menos.
- **3 recortes 9:16 con el motor:** los 3 tramos que se sostienen solos y frenan el dedo. Al motor entra solo el tramo (de 30 a 60 s), cortado del original en 4K casi sin pérdida (CRF 10). En el EDL, `cx` y `cy` siguen la cara. Llamado: «Mira el video completo».
