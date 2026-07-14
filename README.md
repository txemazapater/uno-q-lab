# UNO Q Lab

Laboratorio de experimentación con **Arduino UNO Q**, orientado a documentar pruebas reproducibles sobre hardware, Linux, Arduino y la comunicación entre ambos entornos.

El repositorio nace para evitar pruebas aisladas difíciles de repetir: cada experimento debe dejar constancia del objetivo, montaje, software utilizado, resultados, problemas y conclusiones.

## Primer objetivo

Validar el uso de **Arduino Ethernet Shield 2** con UNO Q:

- compatibilidad física y eléctrica;
- acceso al controlador Ethernet desde el entorno Arduino;
- funcionamiento del bus SPI y selección de chip;
- DHCP e IP estática;
- cliente y servidor TCP;
- servidor HTTP mínimo;
- estabilidad y rendimiento;
- posibilidades de integración con el entorno Linux del UNO Q.

Hasta disponer del hardware, cualquier detalle de pines, librerías o arquitectura se considerará una hipótesis pendiente de validación práctica.

## Principios del laboratorio

1. **Primero observar, después diseñar.**
2. **Una prueba debe responder a una sola pregunta principal.**
3. **Todo resultado negativo también es un resultado útil.**
4. **No ocultar pasos manuales ni condiciones del entorno.**
5. **Separar hechos comprobados, hipótesis y decisiones.**
6. **Preferir ejemplos mínimos antes de construir abstracciones.**

## Estructura

```text
uno-q-lab/
├── README.md
├── docs/
│   ├── ROADMAP.md
│   └── LAB_METHOD.md
├── experiments/
│   └── README.md
├── hardware/
│   └── README.md
└── src/
    └── README.md
```

La estructura crecerá únicamente cuando un experimento real lo requiera.

## Estado

**Fase 0 — Preparación del laboratorio.**

- [x] Repositorio creado.
- [x] Metodología inicial definida.
- [ ] Recepción de los dos Ethernet Shield 2.
- [ ] Identificación exacta de revisión y componentes.
- [ ] Primera prueba de montaje y alimentación.
- [ ] Primer experimento SPI/W5500.

## Convención para experimentos

Cada prueba se almacenará en una carpeta numerada:

```text
experiments/001-ethernet-shield-detection/
├── README.md
├── firmware/
├── linux/
├── captures/
└── results/
```

No todas las carpetas son obligatorias. Solo se crearán las que tengan contenido real.

## Licencia

Pendiente de decidir antes de publicar código reutilizable o documentación técnica extensa.
