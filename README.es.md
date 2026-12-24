# podcast-em-shorts

[![Tu live se convierte en shorts](guia/assets/banner-es.jpg)](https://inematds.github.io/podcast-em-shorts/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

## Qué es

podcast-em-shorts es un kit gratuito en Python que transforma una grabación larga (podcast, live, entrevista o clase) en videos cortos verticales. Lee la transcripción, señala los fragmentos que se entienden por sí solos, recorta en formato 9:16 con el rostro ampliado y la pantalla abajo, escribe los subtítulos palabra por palabra y revisa cada cuadro. Es para quienes graban mucho y no tienen tiempo para editar. Necesitas una computadora con Python y ffmpeg; no hace falta ninguna cuenta, clave ni servicio de pago.

## 📖 Guía de uso

Guía completa (landing + paso a paso): **https://inematds.github.io/podcast-em-shorts/guia/es/**

## Inicio rápido

```bash
git clone https://github.com/inematds/podcast-em-shorts
cd podcast-em-shorts
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt faster-whisper
.venv/bin/python pes.py doutor
.venv/bin/python pes.py novo minha-live --video /caminho/da/live.mp4
.venv/bin/python pes.py tudo minha-live --modelo small --idioma pt
.venv/bin/python pes.py revisao minha-live      # aprueba en la página que se abra
.venv/bin/python pes.py exportar minha-live     # copia solo los aprobados
```

## Cuánto cuesta

La guía y el kit son gratuitos y no se cobra por el uso. Todo se ejecuta en tu computadora, sin cuenta ni clave. Solo necesitas una suscripción si quieres que Claude Code o Codex lleve a cabo los pasos: eso es opcional y consume el límite de tu plan. Consulta el precio en el sitio oficial.

- **🧠 IA:** Opcional: Claude Code o Codex lee la skill del kit, ejecuta los comandos y ayuda a elegir fragmentos y títulos. Eso consume el límite de tu plan.
- **⚙️ Programa, sin IA:** La transcripción, la búsqueda de fragmentos, el corte vertical, los subtítulos, las revisiones y la página de revisión se ejecutan en tu computadora, sin gastar suscripción.

## Qué incluye el kit

Este kit te ayuda a transformar una grabación larga en videos cortos verticales, con subtítulos y revisión, para que solo revises y apruebes en lugar de editar todo a mano. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Programa que hace todo en secuencia](pes/tudo.py)**: transcribe, elige fragmentos sin alertas, corta, revisa los videos y muestra el comando para abrir la revisión.
- **[Transcripción y corrección de palabras](pes/transcrever.py)**: anota el tiempo de cada palabra hablada, o lee una transcripción ya hecha, y cambia los nombres equivocados que le indiques.
- **[Buscador de buenos fragmentos](pes/candidatos.py)**: lista fragmentos de frases completas con puntaje y alertas, como un inicio en medio de la idea. El puntaje no predice la audiencia.
- **[Evaluador de gancho y título](pes/gancho.py)**: califica de 0 a 10 la frase de apertura y el título y señala qué revisar en cada uno.
- **[Montaje del video vertical](pes/render.py)**: encuentra el rostro, corta en 9:16 y pone título y subtítulos, con la palabra hablada resaltada. Si hay webcam, la pantalla va abajo.
- **[Revisión de imagen, sonido y texto](pes/quadros.py)**: revisa muestras del video: pantalla negra, sonido bajo, subtítulos sobre el rostro y cabeza cortada. En el texto, mira inicio, final y duración.
- **[Página de revisión y exportación](pes/revisao.py)**: abre los cortes en el navegador para que apruebes o pidas rehacerlos, y después copia solo los aprobados, con el texto hablado.

**Lo que viene incluido**

- **[Ficha de tu marca](marca/marca.json)**: guarda en un solo lugar los colores, la fuente, el tamaño de los subtítulos, la duración y la cantidad de videos.
- **[Reglas de corte (en portugués)](regras/REGRAS.md)**: explica 32 criterios de un buen corte y quién revisa cada uno, con un espacio aparte para tus propias reglas.
- **[Instrucciones para tu IA (en portugués)](skill/podcast-em-shorts/SKILL.md)**: enseña a Claude Code o a Codex a seguir el orden del trabajo y a detenerse cuando algo falla.
- **[Ejemplos listos](exemplos)**: muestra tres videos cortos sacados de un live de 57 minutos, con los datos de los subtítulos e imágenes de la página de revisión.
- **[Pruebas del programa](tests)**: verifica si el kit funciona en tu computadora, con 36 pruebas y pequeños videos de muestra.

## Comandos

`doutor`, `novo`, `transcrever`, `corrigir`, `palavras`, `candidatos`, `escolher`, `gancho`, `layout`, `render`, `checar-quadros`, `checar-conteudo`, `revisao`, `regra`, `exportar`, `tudo`. Cada uno tiene `--help`.

Para encontrar los índices que se usan en la selección manual:

```bash
.venv/bin/python pes.py palavras minha-live --de 540 --ate 600 --busca "liberdade"
.venv/bin/python pes.py escolher minha-live manual --ajustar s1=1239:1255
```

`palavras <ep> [--de <segundos>] [--ate <segundos>] [--busca <texto>]`
muestra frases completas que se cruzan con el intervalo (límites inclusivos). La búsqueda
ignora mayúsculas y acentos, y se combina con los filtros de tiempo; todos son opcionales.
Cada línea muestra el índice inicial, el tiempo inicial y el índice final:
`[1239] 09:27.7  A IA constrói um paraíso material.[1246]`.
Los índices comienzan en cero y los extremos de `--ajustar` son inclusivos.
`candidatos` también muestra `ini` y `fim` en una tabla fácil de leer.

`tudo` imprime el comando de revisión con el mismo intérprete en ejecución
(incluido el de la venv), con `pes.py` relativo cuando se ejecuta desde la raíz del kit.
`revisao` imprime la dirección y el consejo para acceder desde el celular: ejecútalo con
`--host 0.0.0.0` y usa la IP de esta computadora en la misma red, manteniendo el puerto que se muestra.

- **El kit no publica nada.** Genera, revisa y organiza; tú apruebas.
- Marca (colores, fuente, subtítulos, duración, cantidad) en `marca/marca.json`.
- Reglas del kit en `regras/REGRAS.md`; las tuyas, a partir de R200, en `regras/MINHAS-REGRAS.md`.
- Skill para Claude Code / Codex en `skill/podcast-em-shorts/`.
- Ejemplos reales en `exemplos/` (3 shorts de un live de 57 min).
- Pruebas: `python3 -m unittest discover -s tests -v`.

Detalles técnicos: [docs/SPEC.md](docs/SPEC.md) y [docs/IMPLEMENTACAO.md](docs/IMPLEMENTACAO.md).

Fuente Montserrat bajo la SIL Open Font License (`marca/fontes/OFL.txt`). Detector de rostros YuNet (OpenCV Zoo), descargado en la primera ejecución.

---

Hecho por [INEMA.CLUB](https://inema.club) — IA en la práctica, gratis.