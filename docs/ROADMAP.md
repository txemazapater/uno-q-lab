# Roadmap inicial

Este roadmap describe el orden lógico de investigación. No establece fechas ni presupone que todas las fases sean viables.

## Fase 0 — Preparación

Objetivo: disponer de un entorno documentado y repetible.

- registrar modelo y revisión del UNO Q;
- registrar revisión de cada Ethernet Shield 2;
- fotografiar el montaje;
- anotar fuente de alimentación, cableado y equipo de red;
- capturar versiones del sistema, core, IDE/CLI y librerías;
- preparar una prueba de referencia sin shield.

## Fase 1 — Compatibilidad básica

Pregunta principal: **¿puede el entorno Arduino del UNO Q comunicarse de forma fiable con el W5500?**

Pruebas previstas:

1. inspección física del apilado y posibles interferencias;
2. comprobación de alimentación y temperatura;
3. identificación del bus SPI disponible;
4. verificación de las líneas CS del Ethernet y de la microSD;
5. inicialización mínima del controlador;
6. lectura del estado de enlace;
7. repetición de la prueba con ambos shields.

Criterio de salida: ambos shields se detectan de forma reproducible o queda documentada la causa concreta que lo impide.

## Fase 2 — Red mínima

Pregunta principal: **¿funciona como interfaz Ethernet estable desde el firmware Arduino?**

- obtención de dirección mediante DHCP;
- configuración con IP estática;
- resolución DNS;
- cliente TCP mínimo;
- servidor TCP mínimo;
- cliente HTTP;
- servidor HTTP mínimo;
- recuperación tras desconectar y reconectar el cable.

## Fase 3 — Caracterización

Pregunta principal: **¿qué prestaciones y límites reales tiene la combinación?**

- latencia;
- throughput útil;
- carga del microcontrolador;
- frecuencia SPI efectiva;
- conexiones simultáneas;
- estabilidad prolongada;
- comportamiento ante pérdida de DHCP, enlace o alimentación parcial;
- comparación entre ambos shields.

No se optimizará antes de disponer de medidas base.

## Fase 4 — Integración UNO Q

Pregunta principal: **¿cómo pueden cooperar Linux y el entorno Arduino sin duplicar innecesariamente funciones?**

Líneas de investigación:

- intercambio de órdenes y datos entre Linux y Arduino;
- propiedad del W5500: Arduino, Linux o servicio puente;
- API local mínima;
- colas y buffers;
- recuperación ante reinicio de uno de los dos entornos;
- seguridad y aislamiento;
- utilidad real frente al Ethernet ya disponible por otras vías.

## Fase 5 — Componentes reutilizables

Solo se abordará si las fases anteriores muestran una necesidad clara.

Posibles resultados:

- biblioteca de diagnóstico;
- servicio puente;
- protocolo local;
- ejemplos de referencia;
- módulo reutilizable para futuros dispositivos o proyectos retro.

## Regla de avance

Una fase no se considera completada porque una demostración funcione una vez. Debe existir:

- procedimiento reproducible;
- código o comandos conservados;
- resultado registrado;
- limitaciones conocidas;
- conclusión explícita.
