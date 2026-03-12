---
title: 'Performance Schema en MySQL (III): Estrategias de Fine-Tuning y Optimización'
date: '08-03-2026 11:00'
taxonomy:
    category:
        - Inquietudes
    tag:
        - bases-de-datos
        - mysql
        - performance
        - fine-tuning
        - indices
---
Extraer datos es solo la mitad del camino. Una vez que hemos analizado las métricas y cuellos de botella mediante Performance Schema y el esquema `sys`, nos enfrentamos a la etapa más crucial: tomar acciones. Veremos entonces cómo traducir los datos en estrategias sólidas de *fine-tuning* a nivel de servidor, optimización de índices y particionamiento de tablas.

## 1. Estrategia de Fine-Tuning Global

El *fine-tuning* consiste en ajustar la configuración de memoria y procesamiento (`my.cnf`) basándonos en evidencia.

- **Innodb Buffer Pool**: Si las consultas a `sys.io_global_by_file_by_bytes` revelan una cantidad asfixiante de lecturas en disco (*read waits* altos) sobre tablas de datos `.ibd`, probablemente el caché de lectura principal es muy pequeño. La métrica te guía para aumentar `innodb_buffer_pool_size` a un nivel adecuado (idealmente entre el 50% y el 70% de la RAM en servidores dedicados a BBDD).
- **Tablas Temporales y Ordenaciones**: Si notamos mediante PS que un gran porcentaje de eventos caen en `Created_tmp_disk_tables` o vemos muchos tiempos altos en la etapa de `filesort`, puede significar dos cosas: faltan índices estructurados u ocupan demasiado espacio. A nivel de servidor, podemos aumentar prudentemente `sort_buffer_size` o `tmp_table_size`, permitiendo que el cálculo se procese velozmente en memoria RAM en lugar de escribir a los lentos discos.

## 2. Estrategia y Optimización de Índices

Como vimos, el Performance Schema identifica sin piedad los *Full Table Scans* y los índices inútiles. La estrategia de índices debe ser quirúrgica:

- **Purgar lo que no se usa**: El primer paso tras analizar `sys.schema_unused_indexes` es eliminar esos índices "basura". Un índice menos implica un paso menos para mantener actualizados los árboles B-Tree en cada `INSERT` o `UPDATE`, liberando recursos de disco, RAM y CPU instantáneamente.
- **Índices Compuestos Inteligentes**: Al identificar una consulta costosa (como vimos en `sys.statement_analysis`), no te limites a crear un índice por cada columna que aparezca en el `WHERE`. Emplea índices compuestos considerando la selectividad y el orden:
  1. Columnas utilizadas en cláusulas de igualdad exclusivas (`WHERE estado = 'activo'`).
  2. Columnas de rangos (`fecha > '2023-01-01'`).
  3. Y crucial: las columnas del `ORDER BY`, para evitar el doloroso *filesort*.

## 3. Estrategia de Particionamiento de Tablas

A veces, añadir un índice no es suficiente. Si mediante Performance Schema detectamos tiempos altísimos en `table_io_waits_summary_by_table` sobre una tabla histórica (por ejemplo, pagos o logs de usuario) con cientos de millones de registros, un árbol de índice muy profundo también pasará su factura de penalización al consultar o insertar. Aquí llega el **Particionamiento**.

El particionamiento divide lógicamente una gran tabla física en varias "sub-tablas" invisibles para la aplicación. La estrategia al aplicar los datos de PS es la siguiente:

- **Elegir la clave de partición correcta**: Usualmente se usa partición por RANGO (RANGE) para datos analíticos o históricos (ej. por semana, mes o año).
- **Maximizar el "Partition Pruning"**: Cuando las sentencias recogidas en PS incluyen casi siempre la fecha en la cláusula `WHERE`, el particionamiento logra su magia: el *Partition Pruning* (poda de particiones). El motor MySQL ignora físicamente las particiones que no encajan en las fechas, consultando solo una fracción mínima del disco y los índices de esa partición.
- **Borrado Eficiente**: Las tablas masivas con alta rotación sufren al eliminar datos antiguos (muchos *locks* medibles en `data_locks`). Al particionar por fecha, puedes usar `ALTER TABLE ... DROP PARTITION` en vez de un costoso `DELETE`, un proceso que libera decenas de gigas en milisegundos sin bloqueos de transacción.

## Conclusión

El rendimiento no es cuestión de suerte, tampoco se arregla ciegamente "comprando un servidor más potente". El flujo de un verdadero experto debe ser un ciclo continuo: **Medir** (mantener PS activo y recolectando), **Analizar** (interpretar métricas recurrentes detectando los dolores del sistema) y **Actuar** (aplicar estrategias de Índices, Tuning o Particiones). Solo así se garantiza una arquitectura a prueba de balas y escalable.
