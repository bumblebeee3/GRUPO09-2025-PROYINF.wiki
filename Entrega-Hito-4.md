# Análisis de Calidad y Arquitectura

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

---

# Iteración de Historias de Usuario

## 1. Evaluación General del Desarrollo

En los Hitos 2 y 3 se implementaron y probaron las Historias de Usuario correspondientes a la visualización de resultados de los alumnos mediante gráficos interactivos y la simulación de integración con Google Classroom para la gestión de cursos y ensayos.  
Ambas funcionalidades se encuentran documentadas en los **issues** del repositorio, junto con sus tareas y commits asociados ([HU Hito 2](https://github.com/frkalejandro/GRUPO09-2025-PROYINF/issues/11), [HU Hito 3](https://github.com/frkalejandro/GRUPO09-2025-PROYINF/issues/10)).

Durante el Hito 3 se ejecutaron pruebas unitarias sobre los endpoints del backend, las cuales confirmaron que:

- Los endpoints `/api/tag-stats/:student_email` y `/api/score-timeseries/:student_email` funcionan correctamente y devuelven datos consistentes.  
- La base de datos responde adecuadamente, sin errores de integridad o fallos en las relaciones entre tablas (`results`, `results_detail`, `student_exams`).  
- La simulación de sincronización con Classroom (rutas `/api/internal-courses`, `/import-students`, `/assign`) opera sin errores y mantiene la integridad de los datos importados.

Los resultados fueron **satisfactorios**, y la evaluación de arquitectura del punto anterior demostró que la solución cumple los principales atributos de calidad priorizados: **modularidad, rendimiento, usabilidad e interoperabilidad**.  
Por tanto, el foco de esta iteración no es corregir errores, sino **optimizar detalles técnicos y mejorar la mantenibilidad y robustez del sistema**.

---

## 2. Modificaciones de Artefactos y Código

Tras la revisión de arquitectura y los resultados de pruebas, se realizaron pequeños ajustes en el código y la documentación, con el objetivo de reforzar la calidad del software sin alterar su comportamiento funcional.

| Componente / Archivo | Modificación Realizada | Rationale (Justificación) |
|-----------------------|-----------------------|---------------------------|
| **Frontend – `ResultadosGraficos.js`** | Se agregó manejo de errores (`try/catch`) en las llamadas `fetch` a los endpoints de resultados. | Permitir una respuesta controlada en caso de que la API no devuelva datos o haya demoras en el servidor (**confiabilidad**). |
| **Frontend – `ResultadosGraficos.js`** | Se añadió un mensaje informativo cuando el alumno no tiene resultados disponibles. | Mejorar la **usabilidad** y entregar feedback visual al usuario final. |
| **Frontend – `InternalClassroom.js`** | Se actualizaron los comentarios y textos de la interfaz para aclarar que la integración con Google Classroom es **simulada**. | Evitar confusiones sobre el alcance real del sistema y mantener la **transparencia funcional**. |
| **Backend – `server.js`** | Se documentaron las secciones relacionadas con la simulación (`/api/internal-courses`, `/import-students`, `/assign`) indicando que no hay conexión con la API real. | Mejorar la **mantenibilidad** y facilitar futuras integraciones reales con Google Classroom. |
| **Backend – `server.js`** | Se agregó validación adicional en el endpoint `/api/internal-courses/:id/import-students` para prevenir la duplicación de alumnos. | Refuerza la **integridad de datos** y previene errores en cursos con listas grandes. |
| **Backend – `db.js`** | Se revisaron índices e integridad referencial (sin cambios funcionales). | Verificar consistencia estructural de la base de datos y mantener el **rendimiento** en consultas analíticas. |

> *Nota:* No fue necesario modificar la estructura de las tablas ni la lógica de negocio general, ya que los componentes cumplen correctamente sus objetivos y responden de acuerdo con las pruebas realizadas.

---

## 3. Incorporación de Nuevas Versiones

Las modificaciones descritas se integraron en nuevas versiones de la plataforma, registradas en los commits correspondientes del [respositorio](https://github.com/frkalejandro/GRUPO09-2025-PROYINF).

- **Frontend actualizado:**  
  - El componente `ResultadosGraficos.js` incluye manejo de errores y mensajes de estado.  
  - Se revisaron los estilos y textos del módulo de simulación (`InternalClassroom.js`).  

- **Backend actualizado:**  
  - `server.js` documentado con etiquetas de simulación.  
  - Validaciones adicionales en importación de alumnos.  

- **Base de datos:**  
  - Estructura validada sin cambios.  

Estas actualizaciones fueron **verificadas en entorno local (Docker)**, confirmando su correcto funcionamiento y compatibilidad con la versión previa de la base de datos.  
No se registraron regresiones ni conflictos con el código existente.

---

## 4. Rationale General

Las decisiones de esta iteración se justifican desde una perspectiva arquitectónica y de calidad:

- **Mantenibilidad:** documentar el código y modularizar las funciones evita errores futuros y facilita integraciones reales.  
- **Confiabilidad:** el manejo de errores en las peticiones garantiza que el usuario no experimente fallos inesperados en la interfaz.  
- **Usabilidad:** mostrar mensajes claros mejora la experiencia de los alumnos y docentes.  
- **Escalabilidad:** mantener los endpoints independientes permite integrar fácilmente nuevas materias, métricas o fuentes de datos.

---

## 5. Conclusión de la Iteración

El sistema mantiene un **estado funcional estable**, con mejoras incrementales que refuerzan su calidad sin modificar su estructura principal.  
Las pruebas del Hito 3 y la evaluación arquitectónica confirman que la arquitectura actual —basada en **React, Node.js, Express y PostgreSQL**— cumple con los objetivos del cliente y está preparada para escalar en etapas futuras.

Con esta iteración se logra:
- Consolidar la arquitectura implementada.  
- Aumentar la robustez y mantenibilidad del código.  
- Dejar la plataforma lista para incorporar nuevas funcionalidades en los próximos hitos (por ejemplo, integración real con Google Classroom o carga de datos históricos).

**Estado final:**  
- Plataforma operativa, con nuevas versiones integradas y documentadas.  
- Sin errores funcionales ni fallas detectadas en pruebas.  
- Mejoras aplicadas enfocadas en calidad, rendimiento y mantenibilidad.

# Actualización del trabajo realizado durante el hito:

[Registros del trabajo realizado](https://github.com/frkalejandro/GRUPO09-2025-PROYINF/wiki/Registro-del-trabajo-realizado)