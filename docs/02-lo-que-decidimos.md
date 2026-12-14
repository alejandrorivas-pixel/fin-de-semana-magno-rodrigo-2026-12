# 2. Lo que decidimos

Después del fin de semana, Alex tomó estas decisiones sobre la base de Magno. Son el punto de partida del trabajo. El orden de ejecución es propuesta nuestra y está en el [documento 3](03-como-lo-aterrizamos.md).

## 1. Construir al lado y migrar después

- Las capas nuevas se construyen junto a lo que ya funciona. La app sigue leyendo lo de hoy mientras tanto.
- Cuando el oro esté listo, cada pantalla se pasa a leer del oro, una por una.
- Se descartó reestructurar todo de golpe: obligaba a reescribir la app entera y a tenerla caída.

## 2. Todos los datos son valiosos; solo se curan

- No se borra nada que tenga datos.
- Lo que no tiene datos ni escrituras se quita, después de un respaldo comprobado.
- Los módulos que ya no se usan se retiran de la app, pero sus datos se guardan aparte.
- Lo viejo que sirve se une a lo vigente. Por ejemplo, los prospectos de un sistema anterior pasan al CRM actual.

## 3. Todo entra por el crudo

- Todo dato pasa primero por bronce, sin excepción.
- La clave es **dividir por departamentos** y hacer los cruces en la capa semántica.

## 4. También entra la historia

- Magno tiene años de notas operativas: propiedades, comparativos de mercado y seguimiento.
- Esas notas también entran al crudo. Son la materia prima de la ciencia de datos futura.

## 5. Primero cálculo, después predicción

- Primero entra un agente data analyst para cálculos sobre el oro.
- La predicción viene después, cuando haya historia limpia suficiente.

## 6. Primero quitar, luego agregar

- En las pantallas, primero se quitan y se ajustan funciones. Las nuevas van después.
- Al final, el panel que el equipo ya usa a diario se pasa a leer del oro.

## 7. Dónde vive

- Rodrigo sugirió AWS o Postgres. Por ahora seguimos en la base Postgres que ya usamos: la decisión fue curarla y reorganizarla ahí.
- Cada capa puede vivir en un esquema propio dentro de esa base.
- La base se puede exportar completa, así que mudarla después es posible. Cuándo conviene es una de las [preguntas para Rodrigo](05-preguntas-para-rodrigo.md).
