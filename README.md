# Práctica SQL básica en MySQL

Ejercicio de aprendizaje: crear una base y una tabla, revisarla, insertar datos y corregirlos.

## Archivos
- `Guia_paso_a_paso.docx`: explicación de cada comando y sus diferencias.

## Cómo ejecutarlo
Copiar los comandos de la guía en MySQL Workbench y ejecutar con `Ctrl + Shift + Enter`.
Si la tabla `producto` ya existe, usar otra base para no tocar tus datos.

## Lo aprendido
- `ALTER TABLE` cambia la estructura; `UPDATE` cambia los datos.
- Advertencia 1265 (`Data truncated`): el nombre no cabía en la columna y se cortó. Solución: agrandarla y reescribir el dato.

## Pendiente
Insertar los productos 4 y 5, `DELETE`, `DROP TABLE` de práctica y relación entre `Curso` y `Alumno` (clave foránea).
