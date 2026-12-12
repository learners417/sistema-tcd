---
name: mi-cerebro
description: "Arma y actualiza el cerebro del negocio de un cliente de Tu Clínica Digital (su historia, su voz, su oferta, su avatar, su método, su marca y sus números) en una carpeta «Mi cerebro» que leen todas las demás skills del Sistema TCD. Usar la primera vez que el cliente instala el sistema y cada vez que algo cambia. Frases típicas: «arma mi cerebro», «empecemos», «configura el sistema», «actualiza mi oferta», «cambié mi precio», «aprende cómo hablo», «esta es mi voz»."
---

# Mi cerebro

Todo lo que hace el Sistema TCD sale de acá. Sin cerebro, ninguna otra skill escribe una línea en nombre del cliente.

## 1. Dónde vive
Buscar primero; crear solo si no existe.
1. Una carpeta conectada de la compu del cliente: `Mi cerebro/`.
2. Si no hay carpeta conectada: una carpeta «Mi cerebro» en Google Drive (conector de Drive).
3. Si no hay ninguna de las dos: entregar los archivos y pedir que los suba a un proyecto de Claude llamado «Mi negocio».

Si ya existe, leerla entera antes de preguntar nada. Solo se pregunta lo que falta.

## 2. Los archivos
Uno por tema, cortos (menos de una pantalla cada uno), en markdown.

| Archivo | Qué guarda |
|---|---|
| `yo.md` | Quién es, su historia en 5 hechos, por qué hace lo que hace, credenciales y números de autoridad que puede probar |
| `voz.md` | Trato (tú o vos), palabras que usa, palabras que nunca, 3 a 5 frases suyas tal cual las dijo, cuánto confronta, su humor |
| `oferta.md` | La escalera de precios de menor a mayor, qué incluye cada escalón, la promesa con número y fecha, la garantía exacta, los cupos reales, el link de su video y el de su agenda |
| `avatar.md` | A quién sirve, definido por conducta (qué ya hizo, qué ya logró) y nunca solo por profesión; el obstáculo de su momento; lo que probó y no le funcionó; sus palabras |
| `metodo.md` | El método en etapas con nombre, qué logra la persona en cada una y el número que se puede verificar al final |
| `marca.md` | Colores (hex), letras, fotos y objetos propios, lugares donde graba, lo que nunca va (fondos, efectos), link a su landing o manual de marca |
| `numeros.md` | Meta de facturación y fecha, ticket promedio, objetivos de asistencia y cierre, presupuesto de pauta por día, quién puede tomar la llamada (inversión mínima) |
| `reglas.md` | Copia de `references/reglas-tcd.md` más las reglas propias que el cliente sume |
| `decisiones.md` | Una línea fechada por cada decisión («12 feb · subí la mentoría a 1.500») |

## 3. La entrevista
- Antes de preguntar, pedir sus links (landing, Instagram, página de la oferta, su plan de negocio) y leerlos. Lo que ya esté ahí no se pregunta.
- Un tema por vez y como mucho 4 preguntas por mensaje. Cuando hay opciones, en botones, con la recomendación primero.
- La voz sale de material real: pedir 3 piezas suyas (un audio o mensaje a un consultante, un post, una transcripción de llamada) y copiar las frases tal cual. Nunca inventar una frase y atribuírsela.
- Números de autoridad: solo los que el cliente puede probar. Si dice «más de 500 pacientes», preguntar de dónde sale el número y anotar la fuente al lado.
- Al cerrar cada archivo, mostrar un resumen de 5 líneas y guardar con su ok.

## 4. Actualizar
Cuando algo cambia (precio, cupos, promesa, link), editar solo esa línea, sumarla a `decisiones.md` con la fecha y decir en una línea qué skills cambian lo que producen.

## 5. Al terminar la primera vez
- Decirle en 3 líneas lo que ya puede pedir: «edita este reel», «hazme anuncios», «prepárame la llamada con…», «mis números».
- Ofrecer la revisión de cada lunes (skill lunes-de-numeros) como tarea programada. Crearla solo si dice que sí.
- Recomendarle conectar El Consultorio, Meta Ads, Fathom y Google Drive si todavía no están.
