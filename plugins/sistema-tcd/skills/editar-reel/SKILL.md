---
name: editar-reel
description: Edita los videos crudos de un cliente de Tu Clínica Digital con su marca (reels hablados, reels de frase, anuncios, recortes verticales de videos largos y el video largo de YouTube) y arma carruseles del mismo contenido. Usar cuando el cliente dice «edita este reel», «edita este video», «saca los recortes», «arma el anuncio con estas piezas», «hazme un carrusel de este video» o sube un crudo.
---

# Editar reel

## 0. Antes de tocar nada
- Abrir el cerebro del cliente (carpeta «Mi cerebro»: en la compu, en Google Drive o en el proyecto «Mi negocio»). Leer `marca.md`, `voz.md` y `reglas.md`. Si no existe, correr primero la skill mi-cerebro.
- La marca del cliente manda: sus colores, sus letras y sus fotos. Nunca la de Tu Clínica Digital.
- Pedir lo que falte en UNA sola pregunta: el crudo (sin subtítulos pegados), el tipo de pieza (reel, anuncio, recorte o largo) y la palabra clave del llamado.

## 1. El motor
- La edición corre en la compu del cliente, con Claude Code o con la terminal del escritorio. El motor es /editar-reel (Nicole Brener, licencia MIT, github.com/nicolebrener/editar-reel) y esta skill pone la marca encima.
- Instalarlo una sola vez siguiendo `references/tecnica.md` §1. Antes de instalar, leer su `scripts/setup.py` y lo que descarga.
- Sin el motor (por ejemplo, desde el chat del celular), usar `references/tecnica.md` §3 a §5 con ffmpeg y Python.

## 2. La marca en el motor
Con `marca.md`, armar una vez el `config.json` y el `reel.json` del cliente (detalle en `references/tecnica.md` §2):
- Nombre, usuario de Instagram y carpeta de crudos del cliente.
- Subtítulos con su letra principal; la palabra que da vuelta la frase, con su letra de acento y su color de acento.
- Color cálido y suave; nunca looks de cine ni de película vieja.
- Sin efectos de sonido de librería: si suena algo, que sea un objeto real de la toma.
- Nunca del motor: presets Pop, Girly, Arco ni Impacto; garabatos, notas, stickers, brillitos, letra manuscrita, destellos, la tarjeta de perfil.

## 3. Reglas de edición
- Los subtítulos dicen lo que la persona dijo, tal como lo dijo. Los textos en pantalla, el llamado y la placa final siguen el trato de `voz.md`.
- Si el crudo es una grabación acompañada (otra persona le dicta el guion), en el corte entran solo las frases del cliente. Cuando una frase se repite, vale la última toma.
- Orden: gancho → obstáculo o error → autoridad → método → llamado. Para anuncios, la estructura de la skill anuncios-que-agendan.
- Gancho directo, nunca anunciado. Silencios de más de 0,3 s, afuera.
- Alternar plano normal y acercado (12 %) en cada salto; el golpe de zoom, solo en la palabra que da vuelta la frase, una vez cada 4 a 8 segundos.
- La cara siempre libre de texto. Nada de letra chica.
- El llamado: el que diga `oferta.md` para ese tipo de pieza, y la placa final de 2,5 s.

## 4. Anuncios por piezas
Si el crudo trae piezas con código dicho en voz alta («G seis», pausa, la pieza, pausa), cortar por las pausas, etiquetar cada pieza con su código y armar las combinaciones que pida la skill anuncios-que-agendan. Cada archivo se llama por sus piezas (G6-E2-S1-Q1-C1).

## 5. Video largo y recortes
Seguir `references/tecnica.md` §6: el largo en 16:9 y 3 recortes verticales de 30 a 60 s que se sostienen solos, con el llamado «Mira el video completo».

## 6. Carruseles
7 láminas 4:5: el gancho del video es la lámina 1, las frases fuertes son las láminas de lectura y el llamado aparece más de una vez, no solo al final. En Canva (si está conectado) o como PNG, con los colores y letras de `marca.md`.

## 7. Antes de entregar
- Renderizar de 6 a 12 cuadros clave en una hoja de contacto y revisar que el texto no tape la cara ni se salga.
- Entregar cada pieza con una línea: revisar con sonido, qué tomas de apoyo faltaron y si hubo que difuminar algo pegado.
- Anotar cada corrección del cliente en `decisiones.md` del cerebro, para que la próxima pieza ya salga así.
