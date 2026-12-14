# 5. Preguntas para Rodrigo

Lo que nos dijiste y lo que todavía nos falta. Están en el orden del plan.

1. **Dónde vive.** Nos dijiste que nuestro volumen es poco y que sirve AWS o Postgres. Nos falta saber qué señal nos diría que ya toca salir de una sola base.
2. **ID fijo.** Ya tenemos la regla: el código es un apodo, la casa lleva un ID fijo y lo que sale pasa a obsoletos. Nos falta cómo unir los duplicados que ya existen. ¿Tabla de equivalencias o registro maestro?
3. **Historia de precios.** Nos dijiste que cada cambio quede en una bitácora, en tabla aparte. Para precios de mercado que cambian seguido, ¿fotos periódicas o un registro por cambio?
4. **El diccionario.** ¿En qué formato escribes la ontología para que un agente la lea bien? ¿Cuánto detalle por campo? Dejamos un [ejemplo nuestro](../recursos/ontologia-ejemplo.yaml) para que lo corrijas.
5. **Cargas en cadena.** Nos explicaste los lotes con horarios encadenados. Somos un equipo chico sin quien opere infraestructura. ¿Con qué herramienta lo orquestarías?
6. **Departamentos.** Nos dijiste un almacén por departamento y cruces por una llave común. ¿Un modelo semántico por departamento o uno general para toda la empresa?
7. **Audios y notas.** Ya sabemos que van a «la presa», en tablas de metadatos. ¿Cuál es la tabla mínima para empezar con llamadas, audios y años de notas?
8. **Costo por proceso.** Nos dijiste vigilar a diario y llevar una hoja de gasto por área. Nos falta cómo ligar lo que gasta un agente con el resultado que trae. Así empezamos la [hoja](../recursos/costo-por-proceso.csv).
