# Cómo subir contenido

## Reglas de nombres (importante)

- Todo en **minúsculas**, sin espacios ni acentos, separado con guiones: `integral-definida`, `foto-pizarron-2026-12-03.jpg`.
- Los temas llevan número para que salgan en orden: `01-vectores`, `02-rectas-y-planos`.
- Cada tema tiene su carpeta con `index.md` (notas) y `ejercicios.md`.

## Método 1: desde el navegador (el más fácil)

1. Entra al repositorio en GitHub y navega hasta la carpeta del tema dentro de `docs/`.
2. Pulsa **Add file → Upload files** y arrastra tus fotos o archivos a `fotos/`.
3. Para crear una nota nueva: **Add file → Create new file**, escribe la ruta completa (por ejemplo `docs/calculo-integral/02-tecnicas/index.md`) y pega el contenido.
4. Abajo, en **Commit changes**, escribe un mensaje corto (`Agrego notas de vectores`).
5. Elige **Create a new branch** y pulsa **Propose changes** (esto crea un Pull Request).
6. Otra persona del grupo lo revisa y lo acepta con **Merge pull request**. El sitio se actualiza solo en unos minutos.

## Método 2: GitHub Desktop (para cuando ya se animen)

1. Instala GitHub Desktop e inicia sesión.
2. Clona el repositorio.
3. Crea una rama nueva (`Branch → New branch`), copia tus archivos a la carpeta correcta.
4. `Commit` → `Publish branch` → `Create Pull Request`.

## Antes de subir una foto

- Que se lea bien y esté derecha.
- Comprímela (idealmente menos de 1 MB). Una foto de celular suele pesar 3-6 MB.
- Nombre con fecha y tema: `foto-pizarron-2026-12-03.jpg`.
- Para insertarla en la nota: `![Descripción](fotos/foto-pizarron-2026-12-03.jpg)`.

## Tema nuevo

Copia la carpeta `plantilla-tema/` (está en la raíz del repo, fuera de `docs/`), renómbrala con número y nombre, y muévela dentro de la materia.

## Buenas prácticas

- No edites lo que escribió otra persona sin avisar: usa comentarios en el Pull Request.
- Una rama por aportación, y revisa antes de aceptar.
- Si algo se borra por error, el historial de GitHub lo recupera.
