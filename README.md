# Apuntes IA

Notas, ejercicios, fotos y tareas del grupo, organizados por **materia** y **tema**.
Se publican automáticamente como sitio web (MkDocs Material + GitHub Pages).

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
