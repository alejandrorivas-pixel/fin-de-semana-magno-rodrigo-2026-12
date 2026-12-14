# Fin de semana de trabajo · Magno × Rodrigo Mendoza

**Guadalajara, Jalisco · 11 al 13 de diciembre de 2026**

Resumen público de lo que trabajamos y aprendimos en tres días con Rodrigo Mendoza Cortés. Lo escribimos para él y para quien quiera aplicar lo mismo en su empresa.

> Sin datos de clientes, del equipo ni cifras internas de Magno.

---

## El plan

Llegamos con tres objetivos:

1. Diseñar el ERP de Magno con el dato en el centro.
2. Unir agentes y personas, con comunicación clara entre ellos.
3. Abrir la empresa: que cada persona del equipo trabaje a fondo con IA.

## Las sesiones

| Sesión | Tema | Resultado |
|---|---|---|
| Visión | Adopción de IA en empresas y lo que viene | Las ideas de la sección 2 |
| Datos | De los paneles actuales a un ERP con el dato al centro | La arquitectura de la sección 1 |
| Demo | El WinTeam, el equipo de agentes de Magno | Cómo trabaja, en la sección 3 |
| Producción | El WinTeam publicando durante el fin de semana | Las piezas de la sección 4 |

---

## 1. Lo que aprendimos de datos

Rodrigo trabaja datos empresariales con capas y modelos semánticos. Esto es lo que nos llevamos.

### Capas: bronce, plata y oro


```mermaid
flowchart LR
  A[Fuentes<br/>CRM · WhatsApp · formularios] --> B[Bronce<br/>dato crudo]
  B --> C[Plata<br/>ya en tablas]
  C --> D[Oro<br/>limpio y tipado]
  D --> E[Modelo semántico<br/>tablas y relaciones]
  E --> F[Paneles y agentes]
```

- **Bronce** guarda el dato tal como llega.
- **Plata** lo pone en tablas, todavía sin formato.
- **Oro** es el dato limpio. Al cliente y a los paneles siempre se les muestra el oro.

### Un ID que nunca cambia

- El código de una propiedad es un apodo. Puede cambiar cuando pasa de venta a renta.
- La propiedad necesita un **ID fijo**, separado de cada operación.
- Lo que sale no se borra: pasa a «obsoletos». Sirve después para campañas de reactivación.

### Un diccionario para los agentes

- Una **ontología** describe cada tabla y cada campo.
- Así un agente no escanea toda la base cada vez. Responde más rápido y gasta menos.

### Cargas en orden y con bitácora

- Las cargas corren por lotes y en cadena: la plata no empieza hasta que termina el bronce.
- Cada cambio queda registrado: cuándo se creó, cuándo se modificó y qué cambió.

### Un agente por rol

```mermaid
flowchart TB
  DE[Agente data engineer<br/>arma y vigila los flujos] --> DA[Agente data analyst<br/>modelo semántico y accesos]
  DA --> DI[Diseño<br/>presenta bien el dato]
```

- Separados, para que cuando algo se rompa no haya que revisar todo el flujo.
- Un agente rápido responde sobre tablas chicas de los últimos meses.

### Costo y vigilancia

- Los primeros uno o dos meses se vigilan los flujos casi a diario: que no se rompan y cuánto consume cada uno.
- Si algo gasta de más, se arregla ese mismo día. Después basta una revisión semanal.
- Cada área lleva su indicador de gasto por proceso.

### Predicción

- Pronosticar pide historia limpia: mínimo seis meses, ideal un año o más.
- Lo que manda es la calidad del dato que llega a oro.

### Lo no estructurado

- Videos, PDF y audios son «el mar». Para analizarlos hay que llevarlos a «la presa»: tablas de metadatos.

---

## 2. Ideas de IA y empresa

- **La adopción es el freno.** La IA nativa avanza más rápido que la IA que se adopta por encima de procesos viejos.
- **Lo que viene:** agentes proactivos y de contexto largo, un departamento de IA que escucha a los demás departamentos y un cerebro por área.
- **Agentes compradores:** pronto un cliente mandará a su agente a buscar casa por él.
- **Las personas suben de valor.** Con máquinas trabajando 24/7, lo valioso es quien traduce lo técnico a dirección y de regreso.
- **Una empresa humana y agéntica a la vez.**

---

## 3. Cómo trabaja el WinTeam

Le mostramos a Rodrigo el sistema de agentes que Magno usa todos los días.

```mermaid
flowchart LR
  P[Alex<br/>decide] --> A[Aleina · Claude<br/>coordina y revisa]
  A --> D[DIANA · Codex<br/>escribe el código]
  D --> A
  A --> G[Grok · xAI<br/>segunda revisión]
  G --> A
  A --> P
```

- Cada agente tiene un puesto. La coordinadora no escribe código; quien escribe no se revisa a sí mismo.
- Todo encargo y toda entrega quedan por escrito, con quién lo pidió.
- Antes de publicar: dos revisiones de proveedores distintos, pruebas, tipos y build. Después: prueba en producción.
- Lo que toca dinero, clientes o al equipo lo decide una persona.

---

## 4. Lo que publicamos ese fin de semana

- **Guía definitiva de IA (diciembre 2026):** [magnogi.com/guias/guia-definitiva-ia.pdf](https://www.magnogi.com/guias/guia-definitiva-ia.pdf)
- **Ensayo «48hrs»:** [magnogi.com/winteam/ensayos/48-horas](https://www.magnogi.com/winteam/ensayos/48-horas)
- **El WinTeam:** [magnogi.com/winteam](https://www.magnogi.com/winteam)

---

## 5. Lo que aplicamos primero

1. Un ID fijo para cada propiedad, separado de cada operación.
2. Las capas crudo → limpio → oro.
3. El diccionario de tablas para los agentes.
4. El costo medido por proceso desde el primer día.

---

## Gracias

**Rodrigo Mendoza Cortés**, Agentic AI & Data Engineer · [rmendoza-code.github.io](https://rmendoza-code.github.io)

**Alex Rivas** y **Ángel García**, Magno Grupo Inmobiliario · Guadalajara, Jalisco · [magnogi.com](https://www.magnogi.com)

Escrito con el WinTeam.

---

### English summary

Three-day working session (Dec 11-13, 2026) between Magno, a real estate firm in Guadalajara, and Rodrigo Mendoza, an agentic AI and data engineer. Key takeaways: a bronze-silver-gold data architecture with a semantic model; a fixed ID per property, separate from each deal; an ontology so agents don't rescan the database; one agent per data role; daily cost monitoring for the first months; and clean history before any forecasting. No client, team or internal business data is included.
