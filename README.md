# CIVIX: un solo aviso por avería

Propuesta para gestionar con IA los avisos de los ciudadanos sobre baches, farolas o basura. **La IA propone y el técnico municipal decide.**

Proyecto académico en equipo de 4 personas. Gestión de datos estructurados y no estructurados, Máster en Business Analytics, Universidad Nebrija, diciembre de 2026.

> Es una propuesta de diseño. El sistema no se ha construido ni probado, y las cifras de ahorro son estimaciones.

[Ver la presentación completa (PDF)](CIVIX_presentacion.pdf)

## El problema

El distrito de Chamberí, en Madrid, registró 33.795 avisos en 2017. Cada uno puede traer texto, foto, ubicación o una llamada. Si varios vecinos avisan de lo mismo, se duplican las incidencias y las salidas de las brigadas.

## Cómo funcionaría

```mermaid
flowchart TD
  A[Aviso del ciudadano] --> B[Se guarda tal como llega]
  B --> C[La IA propone categoría y prioridad]
  C --> D{¿Está repetido?}
  D -->|90 % o más| E[Se agrupa y se puede deshacer]
  D -->|Entre 60 y 90 %| F[Lo decide un técnico]
  D -->|Menos de 60 %| G[Incidencia nueva]
  E --> H[Validador con reglas fijas]
  F --> H
  G --> H
  H --> I[El técnico aprueba la orden de trabajo]
```

## Cómo se detecta un aviso repetido

| Señal | Peso |
|---|---|
| Cercanía por GPS | 40 % |
| Parecido de la foto | 30 % |
| Misma categoría | 20 % |
| Cercanía en el tiempo | 10 % |

Nunca se agrupan avisos a más de 100 metros ni de categorías distintas. Los pesos y los umbrales se ajustarían en el piloto con 500 pares de avisos revisados por técnicos.

## Cómo se mediría

| Indicador | Meta del piloto |
|---|---|
| Categorías correctas | 90 % o más |
| Duplicados bien detectados | 85 % o más |
| Agrupaciones deshechas por un técnico | Menos del 2 % |

El equipo estima que liberaría unas 1.700 horas de trabajo al año.

## Privacidad

- Se trabaja con una copia desenfocada de cada foto.
- Ni el teléfono ni la ubicación de quien avisa aparecen en el mapa.
- No se usa reconocimiento facial.

## Mi papel

Diseñé la parte de IA: la clasificación, la detección de duplicados y sus umbrales, el asistente que consulta las ordenanzas, el control del coste y las métricas de evaluación.

## Tecnologías previstas

PostgreSQL y pgvector, arquitectura medallion, modelos de lenguaje, RAG y agentes de IA.
