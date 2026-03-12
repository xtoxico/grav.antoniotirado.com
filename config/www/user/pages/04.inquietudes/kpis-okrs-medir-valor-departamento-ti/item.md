---
title: 'KPIs y OKRs: Medir el Valor Real del Departamento TI'
date: '07-02-2026 10:00'
taxonomy:
    category:
        - Inquietudes
    tag:
        - gobernanza-ti
        - tecnologia
        - metrics
        - kpis
        - okrs
        - management
---

"Lo que no se mide, no se puede mejorar", reza el viejo adagio del *management*. Pero en el mundo de la tecnología, a menudo el problema no es la falta de métricas, sino la abundancia de métricas irrelevantes. 

Históricamente, los departamentos de TI han medido su éxito basándose en indicadores puramente técnicos: el famoso tiempo de actividad (*Uptime* o del 99,99%), el número de *tickets* de soporte resueltos, o las líneas de código producidas.

El problema es que a la Junta Directiva (C-Level) no le importan las líneas de código ni el porcentaje exacto de CPU consumido por un clúster de Kubernetes, a menos que eso impacte en los ingresos, la satisfacción del cliente o el riesgo corporativo. La verdadera Gobernanza de TI exige **alinear las métricas tecnológicas con los objetivos estratégicos del negocio**.

Aquí es donde entran en juego los **KPIs** (Key Performance Indicators) y los **OKRs** (Objectives and Key Results).

## KPIs vs OKRs: ¿Cuál es la Diferencia?

Antes de entrar en ejemplos, es vital distinguir ambas herramientas, ya que son complementarias, no excluyentes:

- **KPIs (Indicadores Clave de Rendimiento)**: Miden el "estado de salud" (*Business As Usual*) de un proceso continuo. Piensa en ellos como el salpicadero de un coche: te dicen la velocidad actual, el nivel de gasolina y si el motor está sobrecalentado.
  - *Ejemplo de KPI*: Tiempo Medio de Resolución (MTTR) de incidentes críticos mantenido por debajo de 45 minutos.

- **OKRs (Objetivos y Resultados Clave)**: Fijan la dirección, diseñados para generar cambio, innovación e impacto. Son el GPS que te dice adónde quieres ir y los hitos clave para saber que estás en el camino correcto.
  - *Objetivo (O)*: Inspiracional y cualitativo ("Mejorar radicalmente la fiabilidad de nuestra plataforma de pagos").
  - *Resultados Clave (KRs)*: Cuantitativos (ej. "KR1: Reducir los errores de transacción en un 50%. KR2: Disminuir la latencia del API de pagos de 200ms a 50ms").

## Métricas Técnicas vs Métricas de Valor (El Puente)

El desafío de la Gobernanza es construir un "puente" que traduzca el rendimiento técnico en valor de negocio. Veamos algunos ejemplos:

### 1. El Coste de la Calidad (DevSecOps)
- **Métrica Técnica**: Número de vulnerabilidades críticas detectadas en el *pipeline* de CI/CD por análisis SAST/SCA.
- **KPI de Valor (Gobernanza)**: Porcentaje de despliegues que requieren *rework* (retrabajo) urgente por fallos de seguridad en producción, y su coste asociado en horas de ingeniería frente a lanzamiento de nuevas funcionalidades.

### 2. Eficiencia Financiera (FinOps)
- **Métrica Técnica**: Consumo total de horas de computación en AWS EC2.
- **KPI de Valor (Gobernanza)**: *Unit Economics*. El coste en infraestructura por cada $100 de ingresos generados (o por cada usuario activo mensual). Si tu factura cloud sube un 50% pero tus ingresos suben un 100%, la inversión en TI es un éxito; si ambos suben un 50%, tu tecnología no está escalando eficientemente.

### 3. Velocidad de Entrega (Agile Delivery)
- **Métrica Técnica**: Puntos de historia (Story Points) completados por sprint. (¡Peligro! Esta es una *métrica de vanidad* que se puede inflar artificialmente).
- **KPI de Valor (Gobernanza)**: *Time-to-Market* (Lead Time for Changes). El tiempo promedio que transcurre desde que el negocio aprueba una idea hasta que el código que la implementa está funcionando en producción y generando ingresos.

## DORA Metrics: El Estándar de Oro en DevOps

Si buscas un conjunto de métricas comprobadas para medir el rendimiento de los equipos de entrega de software y operaciones, no puedes ignorar las **DORA Metrics** (desarrolladas por el equipo de *DevOps Research and Assessment*, ahora parte de Google Cloud).

DORA identifica cuatro indicadores clave que diferencian a las organizaciones tecnológicas de alto rendimiento (*Elite Performers*):

1. **Frecuencia de Despliegue**: ¿Cada cuánto tiempo se libera código a producción? (Mide la agilidad técnica).
2. **Tiempo de Entrega de Cambios (Lead Time for Changes)**: Cuánto tiempo pasa desde el *commit* del código hasta que está en producción.
3. **Tiempo Medio de Restauración (MTTR)**: Cuánto se tarda en reparar un fallo crítico en la aplicación o infraestructura en producción.
4. **Tasa de Fallo de Despliegue (Change Failure Rate)**: Qué porcentaje de los despliegues a producción causan fallos que requieren corrección inmediata o marcha atrás (*rollback*).

Las organizaciones con mejor Gobernanza TI son aquellas que logran maximizar las dos primeras (velocidad) sin sacrificar, y de hecho mejorando, las dos últimas (estabilidad).

## Conclusión

El Consejo de Administración no necesita un informe de 50 páginas detallando el rendimiento de cada servidor de base de datos. Necesita cuadros de mando (*Dashboards*) de alto nivel que respondan a tres preguntas clave dictadas por la Gobernanza:
1. ¿Están nuestras inversiones en tecnología acelerando (velocidad/ingresos) o frenando el negocio?
2. ¿Estamos operando dentro de nuestros márgenes de riesgo y seguridad aceptables?
3. ¿Es sostenible financieramente nuestra plataforma técnica a medida que escalamos?

Transformar métricas técnicas opacas en historias claras de valor para el negocio es, probablemente, el trabajo más importante de cualquier líder tecnológico moderno.

¿Cuáles son los 3 o 4 indicadores clave que se reportan regularmente en las reuniones de dirección de tu empresa?
