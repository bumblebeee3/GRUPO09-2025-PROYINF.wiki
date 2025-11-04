# Análisis de Calidad y Arquitectura - Plataforma PAES

## 1. Concerns Clave del Cliente y su Impacto

### 1.1 Integración con Sistemas Externos
**Descripción:** La plataforma actualmente incluye una **simulación interna** de integración con Google Classroom.  
Esta funcionalidad reproduce el flujo de sincronización de cursos, alumnos y asignaciones mediante endpoints propios del sistema, sin conectarse a la API oficial de Google (ya que el equipo no dispone de credenciales válidas).  
El propósito de esta simulación es preparar la arquitectura para una futura integración real, evaluando la interoperabilidad y extensibilidad del sistema.

**Impacto en Atributos de Calidad:**

- **Interoperabilidad:** implementación de APIs REST que imitan la estructura de la API de Google Classroom.  
- **Modificabilidad:** arquitectura modular lista para reemplazar la simulación por una conexión real con mínimos cambios estructurales.  
- **Seguridad:** en una futura integración real se deberá incorporar autenticación OAuth 2.0 para proteger credenciales y datos de usuario.  
- **Disponibilidad:** la futura dependencia de servicios externos podría afectar la estabilidad del sistema si no se implementan mecanismos de tolerancia a fallos.

### 1.2 Generación de Reportes y Gráficos Interactivos
**Descripción:** Requerimiento de procesar y visualizar información por etiquetas y preguntas específicas para identificación de patrones, brechas y oportunidades de mejora.

**Impacto en Atributos de Calidad:**
- **Rendimiento:** Generación eficiente de visualizaciones y procesamiento de datos analíticos
- **Usabilidad:** Interfaz intuitiva para exploración interactiva de datos
- **Modificabilidad:** Flexibilidad para agregar nuevos tipos de gráficos y métricas

### 1.3 Carga y Procesamiento de Datos Históricos
**Descripción:** Necesidad de integrar resultados oficiales del Mineduc y ensayos previos de otras plataformas para contextualizar el análisis de desempeño.

**Impacto en Atributos de Calidad:**
- **Interoperabilidad:** Manejo de múltiples formatos de datos y fuentes heterogéneas
- **Escalabilidad:** Capacidad para procesar grandes volúmenes de datos históricos
- **Mantenibilidad:** Estrategias para limpieza y normalización de datos importados

## 2. Decisiones Arquitectónicas Derivadas

### 2.1 Patrones Implementados
- **Arquitectura en capas** con separación clara entre lógica de negocio y presentación
- **API RESTful** para comunicación entre frontend y backend
- **Base de datos relacional (PostgreSQL)** con esquema optimizado para consultas analíticas
- **Componentes reutilizables** en React JS para gráficos y visualizaciones

### 2.2 Estrategias de Implementación
-  **Simulación asíncrona** de la integración con Classroom para no bloquear la interfaz de usuario.
- **Procesamiento por lotes** para la generación de reportes complejos
- **Almacenamiento en caché** de datos frecuentemente consultados en reportes

## 3. Evaluación de Cobertura de Requisitos

| Concern | Estado | Observaciones y Mejoras Requeridas |
|---------|--------|-----------------------------------|
| Integración Google Classroom | Simulada – validada internamente | Flujo de sincronización de cursos y alumnos funcional; preparado para futura integración real mediante OAuth 2.0. |
| Generación de reportes y gráficos | Implementado | Pruebas exitosas, endpoints funcionando correctamente |
| Carga datos históricos Mineduc | Pendiente | Requiere diseño de ETL para importación y normalización |
| Prácticas libres por etiquetas | Pendiente | Necesita diseño de motor de selección y interfaz de filtrado |

## 4. Trade-offs y Riesgos Identificados

### 4.1 Trade-offs Arquitectónicos

| Decisión | Beneficio | Compromiso |
|----------|-----------|------------|
| PostgreSQL para datos transaccionales y analíticos | Simplicidad operativa | Posible impacto en rendimiento con crecimiento de datos |
| Generación de reportes en tiempo real | Datos siempre actualizados | Mayor carga en base de datos operacional |
| Arquitectura monolítica inicial | Rápido time-to-market | Menor flexibilidad para escalar componentes específicos |

### 4.2 Riesgos Potenciales

**Alto Impacto:**
- Degradación de rendimiento en generación de reportes con aumento de usuarios
- Complejidad en la integración futura con sistemas del Mineduc
- Crecimiento no controlado del volumen de datos históricos

**Medio Impacto:**
- Necesidad de ajustar la simulación al estándar de la API real cuando se disponga de credenciales
- Mantenibilidad del código de visualizaciones ante nuevos requerimientos
- Performance de consultas analíticas complejas

## 5. Recomendaciones de Evolución

### 5.1 Corto Plazo (Sprint siguiente)
- Implementar mecanismos de paginación y lazy loading para reportes grandes
- Diseñar estrategia de caché para consultas frecuentes de reportes
- Establecer monitoreo de performance en endpoints de generación de gráficos

### 5.2 Medio Plazo
- Diseñar arquitectura para módulo de prácticas libres por etiquetas
- Implementar servicio de ETL para carga de datos históricos del Mineduc
- Evaluar separación de base de datos analítica (Data Warehouse)

### 5.3 Largo Plazo
- Considerar migración a arquitectura de microservicios para mejor escalabilidad
- Implementar procesamiento asíncrono para generación de reportes complejos
- Desarrollar estrategia de data mining para análisis predictivo

---

**Estado actual:** Arquitectura funcional y estable, con una integración simulada a Google Classroom y generación de reportes plenamente operativa, requiere planificación para incorporar datos históricos y sistema de prácticas libres. La base tecnológica (Docker, React, Node.js, PostgreSQL) proporciona buena base para evolución futura.