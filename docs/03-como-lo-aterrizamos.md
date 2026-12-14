# 3. Cómo lo aterrizamos

Los pasos 0 y 1 ya están hechos. Del 2 al 8 es nuestra propuesta de orden; puede cambiar.

```mermaid
flowchart TB
  P0[0 · Respaldo comprobado] --> P1[1 · Curar: quitar lo vacío]
  P1 --> P2[2 · Bronce: conectar el crudo]
  P2 --> P3[3 · ID fijo e historia de precios]
  P3 --> P4[4 · Plata y oro por departamento]
  P4 --> P5[5 · Diccionario para los agentes]
  P5 --> P6[6 · Agente data analyst]
  P6 --> P7[7 · Pantallas leen del oro]
  P7 --> P8[8 · Predicción]
```

| Paso | Qué es | Estado |
|---|---|---|
| 0 | Respaldo completo de la base y de los archivos. Se comprobó contra la base viva: sumas de verificación y conteo de filas, tabla por tabla. | Hecho · 12-dic |
| 1 | Quitar las tablas sin datos ni escrituras. Cada una se nombró antes y se aprobó. La migración trae su reversa. | Primer lote hecho · 13-dic |
| 2 | Conectar el crudo: todo lo que entra se guarda tal como llega. | Siguiente |
| 3 | ID fijo para cada propiedad, separado de cada operación. Tabla de historia para los precios de mercado. | Por hacer |
| 4 | Plata y oro por departamento; por ejemplo captación, rentas, administración y finanzas. | Por hacer |
| 5 | El diccionario de tablas y campos que leen los agentes. | Por hacer |
| 6 | Un agente data analyst que calcula sobre el oro. | Por hacer |
| 7 | Cada pantalla pasa a leer del oro, una por una. | Por hacer |
| 8 | Predicción, cuando haya seis meses o más de historia limpia. | Después |

## Reglas que seguimos en cada paso

- Ningún cambio a la base sin respaldo comprobado antes.
- Toda migración trae su reversa escrita y probada.
- La escribe un agente, la revisan dos de proveedores distintos y la aprueba una persona.
- Después de aplicarla se cuentan las filas antes y después.
