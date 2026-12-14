# 6. Cómo trabaja el WinTeam

Le mostramos a Rodrigo el sistema de agentes que Magno usa todos los días. El mapa completo está en la [presentación 2](../presentaciones/2-asi-trabajamos-con-agentes.pdf).

```mermaid
flowchart LR
  P[Alex<br/>decide] --> A[Aleina · Claude<br/>coordina y revisa]
  A --> D[DIANA · Codex<br/>escribe el código]
  D --> A
  A --> G[Grok · xAI<br/>segunda revisión]
  G --> A
  A --> P
```

## Las reglas

- Cada agente tiene un puesto. La coordinadora no escribe código; quien escribe no se revisa a sí mismo.
- Todo encargo y toda entrega quedan por escrito, con quién lo pidió y con qué autoridad.
- Antes de publicar: dos revisiones de proveedores distintos, pruebas, tipos y build. Después: prueba en producción.
- Lo que toca dinero, clientes o al equipo lo decide una persona.

## Un encargo, por dentro

Así se ve un encargo del WinTeam, en versión genérica:

```markdown
# TASK · <título>

Pedido por: <persona y mensaje original> · Para: <agente que lo hace>

## Qué se pide
<una o dos frases, con la cita textual de quien lo pidió>

## Criterios de aceptación
1. <algo que se puede comprobar>
2. <otra cosa comprobable>

## Fuera de alcance
- <lo que no se toca>

## Entrega
- Commit en una rama propia, nunca en la principal.
- Pruebas, tipos y build en verde.
- Un archivo de entrega con lo hecho, la evidencia y cómo deshacerlo.
```

## La entrega cierra el ciclo

- La revisión lee el cambio completo, no un resumen.
- Si hay un «debe», vuelve como corrección. Máximo tres rondas por encargo.
- Toda publicación lleva su «cómo deshacer» escrito antes de salir.
