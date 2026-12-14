# 4. Lo que nos enseñó nuestra propia base

Al revisar la base real para curarla, salieron cuatro lecciones. Ninguna estaba en el plan.

## 1. Buscar en el código no basta para borrar

- Cruzamos cada tabla contra todo el código de nuestros repositorios.
- Varias tablas con datos no aparecían en ningún repositorio y seguían recibiendo datos.
- **Lección:** antes de quitar una tabla se mira si alguien escribe en ella, no solo si el código la nombra.

## 2. Un proceso que actualiza puede borrar la historia

- Un proceso de precios de mercado actualiza cada registro en su lugar.
- El precio nuevo reemplaza al anterior y no queda la serie.
- **Lección:** todo dato que cambia en el tiempo necesita su tabla de historia. Sin ella no hay predicción posible.

## 3. El respaldo no cubre todo

- El respaldo automático de la base no incluye los archivos: fotos, documentos y PDF.
- **Lección:** los archivos se respaldan aparte y se comprueban uno por uno.

## 4. Un respaldo sin comprobar no es respaldo

- En el primer intento de respaldo, la revisión de los archivos salió bien aunque pesaban unos cuantos bytes.
- **Lección:** un respaldo vale cuando se cotejó contra la base viva: filas por tabla y sumas de verificación.
