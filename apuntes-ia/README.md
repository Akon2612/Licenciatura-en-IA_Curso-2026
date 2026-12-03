# Apuntes IA

Notas, ejercicios, fotos y tareas del grupo, organizados por **materia** y **tema**.
Se publican automáticamente como sitio web (MkDocs Material + GitHub Pages).

## Puesta en marcha (una sola vez)

1. Crea el repositorio en GitHub (por ejemplo `apuntes-ia`) y sube todo este contenido.
2. En `mkdocs.yml` cambia `TU-USUARIO` por tu usuario u organización de GitHub (3 líneas).
3. Ve a **Settings → Actions → General → Workflow permissions** y elige **Read and write permissions**.
4. Haz un cambio en `main` (o ve a **Actions** y vuelve a correr el flujo "Publicar sitio"). Espera a que termine en verde.
5. Ve a **Settings → Pages**, elige **Deploy from a branch**, rama **gh-pages**, carpeta **/ (root)**.
6. Tu sitio queda en `https://TU-USUARIO.github.io/apuntes-ia/`.
7. Invita a tus compañeros en **Settings → Collaborators**.

## Cómo se usa

Lee la guía completa en [`docs/guia/como-subir.md`](docs/guia/como-subir.md).

Resumen: todo vive dentro de `docs/`. Cada materia es una carpeta y cada tema es una subcarpeta con:

```
docs/materia/01-nombre-del-tema/
├── index.md        ← notas del tema
├── ejercicios.md   ← ejercicios y soluciones
├── fotos/          ← fotos de pizarrón y cuaderno
└── codigo/         ← solo materias de programación
```

Para un tema nuevo, copia la carpeta `plantilla-tema/` (está en la raíz, no se publica).

## Ver el sitio en tu computadora (opcional)

```bash
pip install -r requirements.txt
mkdocs serve
```

Abre http://127.0.0.1:8000
