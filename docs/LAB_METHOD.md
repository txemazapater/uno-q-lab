# Método de laboratorio

## Objetivo

Conseguir que una prueba pueda ser repetida semanas o meses después sin depender de la memoria de quien la realizó.

## Antes de empezar

Registrar como mínimo:

- fecha;
- autor;
- pregunta que se quiere responder;
- placa y revisión;
- periféricos conectados;
- alimentación;
- topología de red;
- versiones de sistema y herramientas;
- estado inicial conocido.

## Formato de cada experimento

El `README.md` de cada experimento seguirá esta estructura:

```markdown
# EXP-XXX — Título

## Pregunta

## Hipótesis

## Hardware

## Software

## Montaje

## Procedimiento

## Resultado esperado

## Resultado obtenido

## Evidencias

## Incidencias

## Conclusión

## Próximo paso
```

## Estados permitidos

- `PLANNED`: definido pero no ejecutado.
- `RUNNING`: prueba en curso.
- `PASSED`: responde afirmativamente a la pregunta planteada.
- `FAILED`: responde negativamente o no cumple el criterio definido.
- `BLOCKED`: no puede ejecutarse por una dependencia externa.
- `INCONCLUSIVE`: los datos no permiten concluir.

Un fallo técnico no implica que el experimento esté mal hecho. Un resultado ambiguo sí debe marcarse como inconcluso.

## Evidencias

Se conservarán solo evidencias útiles:

- salida serie o logs;
- capturas de red;
- fotografías del montaje;
- mediciones;
- versiones y hashes cuando sean relevantes;
- código exacto utilizado.

Los archivos grandes o binarios no se añadirán sin valorar antes su utilidad y tamaño.

## Repetición

Cuando una prueba cambie de forma significativa, se creará un experimento nuevo o una revisión claramente identificada. No se reescribirá el resultado histórico para que coincida con la conclusión más reciente.

## Seguridad

Antes de energizar un montaje nuevo:

1. revisar orientación y alineación de conectores;
2. comprobar tensiones y niveles lógicos cuando exista duda;
3. evitar conectar simultáneamente alimentaciones incompatibles;
4. detener la prueba ante calentamiento, olor o consumo anómalo;
5. documentar cualquier modificación física.

## Decisiones

Las decisiones de arquitectura deben enlazar los experimentos que las justifican. Cuando no exista evidencia suficiente, se etiquetarán expresamente como provisionales.
