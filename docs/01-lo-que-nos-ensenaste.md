# 1. Lo que nos enseñaste

La parte de datos es de Rodrigo. Lo dejamos escrito como lo entendimos, para que nos corrija.

## Capas: bronce, plata y oro

- **Bronce** guarda el dato tal como llega.
- **Plata** lo pone en tablas, todavía sin formato.
- **Oro** es el dato limpio y tipado. A los paneles y a los clientes solo se les muestra el oro.
- Del oro sale un almacén por departamento y, encima, un **modelo semántico**: tablas y relaciones con nombre de negocio.
- El ERP y el CRM pueden vivir en bases distintas. Se juntan en el almacén por una llave común.

## Un ID que nunca cambia

- El código de una propiedad es un apodo. Cambia cuando pasa de venta a renta.
- La propiedad lleva un **ID fijo**, separado de cada operación.
- Lo que sale no se borra: pasa a «obsoletos». Sirve después para campañas de reactivación.

## Un diccionario para los agentes

- Una **ontología** describe cada tabla y cada campo.
- Así un agente no escanea toda la base cada vez. Responde más rápido y gasta menos.

## Cargas en orden y con bitácora

- Las cargas corren por lotes y en cadena: la plata no empieza hasta que termina el bronce.
- Cada cambio queda registrado: cuándo se creó, cuándo cambió y qué cambió.

## Un agente por rol

```mermaid
flowchart TB
  DE[Data engineer<br/>arma y vigila los flujos] --> DA[Data analyst<br/>modelo semántico y accesos]
  DA --> DI[Presentación<br/>muestra bien el dato]
```

- Separados, para que cuando algo se rompa no haya que revisar todo el flujo.
- El data analyst también decide quién ve qué, por ejemplo por departamento.
- Un agente rápido contesta sobre tablas chicas de los últimos meses.

## Costo y vigilancia

- Los primeros uno o dos meses se vigilan los flujos casi a diario: que no se rompan y cuánto consume cada uno.
- Si algo gasta de más, se arregla ese mismo día. Después basta una revisión semanal.
- Cada área lleva su indicador de gasto por proceso.

## Predicción

- Pronosticar pide historia limpia: mínimo seis meses, ideal un año o más.
- Manda la calidad del dato que llega a oro, no el modelo.

## Lo no estructurado

- Videos, PDF y audios son «el mar». Para analizarlos hay que llevarlos a «la presa»: tablas de metadatos.

## Ideas que salieron en la plática

Salieron de la conversación entre los tres. No las atribuimos a nadie.

- **La adopción es el freno.** La IA nativa avanza más rápido que la IA puesta encima de procesos viejos.
- **Lo que viene:** agentes proactivos y de contexto largo, un departamento de IA que escucha a los demás y un cerebro por área.
- **Agentes compradores:** pronto un cliente mandará a su agente a buscar casa por él.
- **Las personas suben de valor.** Lo valioso es quien traduce lo técnico a dirección y de regreso.
- **Una empresa humana y agéntica a la vez.**
