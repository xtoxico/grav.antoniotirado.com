---
title: 'Performance Schema en MySQL (I): ¿Qué es y qué datos podemos extraer?'
date: '07-03-2026 10:00'
taxonomy:
    category:
        - Inquietudes
    tag:
        - bases-de-datos
        - mysql
        - performance
        - optimizacion
---
Cuando administramos o desarrollamos sobre bases de datos MySQL, tarde o temprano nos enfrentamos a la temida pregunta: *"¿Por qué la base de datos va lenta?"*. Para responder a esto sin adivinar y basándonos puramente en datos, MySQL nos ofrece una herramienta invaluable: **Performance Schema**.

## ¿Qué es Performance Schema?

El Performance Schema (PS) es una característica de MySQL diseñada para monitorizar la ejecución del servidor a muy bajo nivel. A diferencia del histórico `INFORMATION_SCHEMA` (que proporciona metadatos sobre esquemas, tablas y columnas), el Performance Schema se centra estrictamente en el **rendimiento**.

Está implementado utilizando "instrumentos" (puntos de medición insertados directamente en el código fuente del motor de MySQL) y "consumidores" (tablas en memoria donde se almacena esa información). Su diseño garantiza que la sobrecarga en el servidor sea mínima, lo que permite tenerlo activado en entornos de producción.

## Conceptos Clave para Entenderlo

Antes de sumergirnos en los datos, es crucial comprender cómo opera:

1. **Instrumentos (Instruments)**: Son los sensores. Recogen información sobre qué está haciendo una parte específica del código (por ejemplo, tomar un *lock*, abrir un fichero o recibir un paquete de red).
2. **Consumidores (Consumers)**: Son los destinos de los datos que recogen los instrumentos. Básicamente, son las tablas de la base de datos `performance_schema` que consultamos los usuarios.
3. **Eventos (Events)**: Cualquier cosa que el servidor haga y que mida un instrumento: una consulta, una espera por un disco, un bloqueo, etc.

## ¿Qué datos podemos extraer?

El nivel de detalle que ofrece PS es asombroso. Principalmente podemos extraer datos clasificados en estas categorías:

### 1. Eventos de Espera (Waits)
Miden cuánto tiempo tiene que esperar el motor para continuar procesando. Aquí podemos ver si el cuello de botella es el disco (I/O de ficheros), la red (esperando recibir datos del cliente) o la sincronización interna (locks por contención).

### 2. Etapas (Stages)
Una consulta SQL compleja pasa por múltiples fases: *parsing*, apertura de tablas, inicialización, optimización, ejecución, ordenación, etc. PS nos permite ver exactamente en qué etapa del proceso está pasando más tiempo nuestra base de datos. Si una query es lenta porque está creando demasiadas tablas temporales en disco, lo veremos aquí.

### 3. Sentencias SQL (Statements)
Posiblemente la métrica más utilizada. Permite analizar el rendimiento real de las queries sin necesidad de habilitar el clásico y costoso *Slow Query Log*. De las sentencias extraemos:
- Tiempos de ejecución (mínimo, máximo, media).
- Número de ejecuciones totales.
- Filas examinadas versus filas devueltas (el santo grial para detectar falta de índices).
- Cantidad de ordenaciones en memoria o en disco (*filesorts*).

### 4. Transacciones
Podemos rastrear transacciones completas, ver si usaron `AUTOCOMMIT`, y cuánto tiempo mantuvieron ciertas conexiones activas bloqueando recursos.

### 5. Memoria
A partir de MySQL 5.7, Performance Schema permite rastrear el consumo de memoria del propio motor y de cada hilo/conexión. Esto es vital para depurar por qué el servicio MySQL sigue consumiendo más RAM hasta el punto de que el sistema operativo lo mata (*OOM Killer*).

### 6. Errores
Se agrupan los errores SQL devueltos a los clientes. ¿Tienes procesos arrojando errores de sintaxis, violaciones de llaves foráneas o *deadlocks* en silencio? En PS quedarán registrados sumariamente.

En resumen, Performance Schema nos permite mirar bajo el capó de nuestro motor de base de datos con precisión milimétrica. En el siguiente artículo veremos cómo habilitar, configurar y lanzar consultas prácticas para desentrañar qué está afectando nuestro rendimiento diario.
