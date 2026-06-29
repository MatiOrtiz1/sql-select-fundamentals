# Repositorio: sql-select-fundamentals

Este repositorio contiene las consultas fundamentales para la exploración de datos de **TechStore**, desarrolladas durante el curso de Data Analytics de Coderhouse.

## Documentación Técnica

### ¿Por qué es mala práctica usar `SELECT *` en producción?
El uso de asterisco (`*`) debe evitarse en entornos de producción por las siguientes razones:
1. **Rendimiento:** Al solicitar todas las columnas, obligamos a la base de datos a procesar y transferir más datos de los necesarios. Si una tabla tiene muchas columnas (o columnas pesadas tipo `TEXT` o `BLOB`), esto aumenta drásticamente el consumo de red y memoria.
2. **Mantenibilidad:** Si la estructura de la tabla cambia en el futuro (se agregan o eliminan columnas), una consulta que usa `SELECT *` puede romper aplicaciones o reportes que no estaban preparados para recibir campos adicionales o que dependían de un orden específico.
3. **Seguridad:** Existe el riesgo de exponer accidentalmente datos sensibles (como contraseñas, documentos de identidad o salarios) al consultar tablas completas cuando solo se necesitaba una pequeña porción de información.

### ¿Por qué son importantes los alias para un stakeholder no técnico?
Los alias actúan como un "traductor" entre la arquitectura técnica de la base de datos y el lenguaje del negocio. 

**Ejemplo concreto:**
Si un analista entrega una tabla con el nombre de columna `total_amount` a alguien de finanzas, esa persona debe adivinar si el monto incluye impuestos, si es bruto o neto. Al utilizar:
`SELECT total_amount AS monto_total_usd FROM sales;`

El usuario final recibe un reporte claro. Esto evita confusiones, reduce el tiempo de interpretación y permite que los responsables de la toma de decisiones consuman la información directamente sin depender del analista para explicar qué significa cada columna.# sql-select-fundamentals
