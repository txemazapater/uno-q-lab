# Código fuente

Esta carpeta contendrá únicamente componentes reutilizables que hayan nacido de experimentos validados.

El código exploratorio permanecerá junto al experimento que lo originó. Solo se moverá a `src/` cuando:

- exista una necesidad de reutilización real;
- su comportamiento esté documentado;
- disponga de un ejemplo mínimo;
- se conozcan sus limitaciones;
- la abstracción simplifique el trabajo en lugar de ocultar información útil.

Estructura provisional, pendiente de la arquitectura real del UNO Q:

```text
src/
├── arduino/
├── linux/
└── shared/
```

No se crearán estas subcarpetas hasta que exista código que justifique su presencia.
