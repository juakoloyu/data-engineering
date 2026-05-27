# mi-bootcamp

Material propio del bootcamp **Procesamiento de Datos en Tiempo Real** — 12 clases, una por semana.

## Estructura del directorio padre

```
bootcamp-ingenieria-datos/
├── real-time-data-processing-class/    ← repo del profesor (NO tocar a mano)
│   ├── SYLLABUS.md
│   ├── slides/
│   │   ├── lesson-01-esp.html
│   │   ├── lesson-01.html
│   │   └── lesson-02.html
│   └── src-lesson1/, src-lesson2/, ...
│
└── mi-bootcamp/                         ← este directorio
    ├── index.html                       ← página principal (las 12 clases)
    ├── README.md                        ← este archivo
    └── clases/
        ├── clase-01.html                ← clase 1 enriquecida
        └── clase-02.html                ← (a futuro)
```

## Cómo abrir

Abrí `index.html` en el navegador (doble click). Desde ahí navegás a cada clase enriquecida.

## Cómo actualizar el repo del profesor

Cuando el profesor publique una clase nueva:

```bash
cd ../real-time-data-processing-class
git pull
```

Después, para enriquecer la clase nueva:

1. Mirar el HTML del profesor en `real-time-data-processing-class/slides/lesson-XX-esp.html` (o la versión en inglés).
2. Crear `mi-bootcamp/clases/clase-XX.html` basado en ese HTML.
3. Agregar definiciones, analogías, callouts, ejemplos extra para reforzar conceptos.
4. Editar `index.html`: cambiar el `<div class="card pending">` correspondiente por `<a class="card available" href="clases/clase-XX.html">` y el status de `status-pending` a `status-done`.

## Sistema visual

Los HTMLs reusan la misma paleta y tipografía:

| Token | Valor | Uso |
|---|---|---|
| `--cream` | `#f5f2eb` | fondo |
| `--charcoal` | `#1a1a1a` | texto principal |
| `--warm` | `#c65d2a` | acento principal (Bloque 1) |
| `--gold` | `#b8941f` | Bloque 2 |
| `--sage` | `#5a7a5e` | Bloque 3 + status "Enriquecida" |
| `--dusty-blue` | `#5b7e9e` | Bloque 4 + links |
| `--plum` | `#7a5480` | Bloque 5 |
| `--terracotta` | `#c4553d` | Bloque 6 |

Fuentes: **Fraunces** (titulares), **Work Sans** (cuerpo), **JetBrains Mono** (código y metadata).
