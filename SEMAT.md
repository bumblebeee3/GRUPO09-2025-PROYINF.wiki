# Identificación de Alphas (SEMAT) – Proyecto Plataforma PAES SIP

Este documento aplica el marco **SEMAT Essence Kernel** al proyecto universitario desarrollado en colaboración con la **red de colegios SIP de Chile**, con el fin de identificar el estado de los _Alphas_ principales del proyecto.

---

## 1. Oportunidad

- **Descripción**: El proyecto nace de la necesidad de mejorar la preparación de estudiantes de enseñanza media en la PAES, proporcionando una herramienta digital que centralice ensayos, preguntas y seguimiento pedagógico.
    
- **Estado actual**:
    
    - La oportunidad está **claramente identificada y validada** por el contexto educativo y la colaboración con la red SIP.
        
    - Existe un **problema real y urgente**: la preparación efectiva de +22.000 estudiantes y +900 docentes.
        
- **Posible estado SEMAT**: _Identificada -> Clarificada -> Viable_.
    

---

## 2. Stakeholders

- **Principales involucrados**:
    
    - **Estudiantes**: usuarios finales que realizan los ensayos.
        
    - **Docentes**: responsables de crear preguntas, gestionar ensayos y analizar reportes.
        
    - **Institución SIP**: organización colaboradora que valida y apoya el uso de la plataforma.
        
    - **Equipo de desarrollo**: estudiantes universitarios responsables de implementar la solución.
        
- **Estado actual**:
    
    - Stakeholders están **identificados y participando indirectamente** (docentes y SIP).
        
    - Se observa **compromiso parcial** (ej. requerimientos definidos, pruebas de integración en desarrollo).
        
- **Posible estado SEMAT**: _Reconocidos -> Representados_.
    

---

## 3. Requisitos

- **Principales requisitos funcionales**:
    
    - Creación y edición de preguntas tipo PAES.
        
    - Generación de ensayos automáticos o personalizados.
        
    - Acceso de estudiantes con historial de desempeño.
        
    - Estadísticas y reportes para docentes.
        
    - Integración con APIs institucionales de SIP (autenticación y datos).
        
- **Requisitos no funcionales**:
    
    - Escalabilidad para +22.200 estudiantes y +913 docentes.
        
    - Accesibilidad y usabilidad (interfaz intuitiva y responsiva).
        
    - Seguridad en manejo de datos.
        
- **Estado actual**:
    
    - La mayoría de requisitos **fueron implementados parcialmente o completamente** (ej. creación de ensayos, cuentas, reportes).
        
    - Algunos criterios de éxito aún requieren **validación en producción** (ej. pruebas de escalabilidad, integración APIs).
        
- **Posible estado SEMAT**: _Identificados -> Establecidos -> En parte Cumplidos_.
    

---

## 4. Software System

- **Arquitectura técnica**:
    
    - Frontend: React.
        
    - Backend: Node.js + Express (Dockerizado).
        
    - Base de datos: PostgreSQL (Dockerizado).
        
    - Orquestación: docker-compose.
        
- **Funcionalidades ya implementadas**:
    
    - Creación de ensayos.
        
    - Creación de cuentas.
        
    - Manejo de banco de preguntas.
        
    - Seguimiento de progreso.
        
    - Realización de ensayos.
        
- **Estado actual**:
    
    - El sistema está **operativo y probado en el entorno académico**, aunque **faltan validaciones en un entorno real de producción**.
        
- **Posible estado SEMAT**: _Arquitectura definida -> Demostrado -> Operativo (versión inicial)_.
    

---

## 5. Trabajo

- **Organización**:
    
    - Equipo de 4 integrantes.
        
    - Uso de nuevas herramientas durante el proyecto (aprendizaje en proceso).
        
    - Problemas reportados: inexperiencia, carga académica, desincronización de horarios.
        
- **Estado actual**:
    
    - El trabajo fue **planificado y ejecutado parcialmente con éxito**, aunque con dificultades de coordinación.
        
- **Posible estado SEMAT**: _Iniciado -> Coordinado_.
    

---

## 6. Equipo

- **Integrantes**:
    
    - Francisco Alejandro Espinosa Ramírez.
        
    - Bastián Ignacio Torres Campillay.
        
    - Bastián Ulloa Hernández.
        
    - Jorge Ríos Cueva.
        
- **Estado actual**:
    
    - Equipo multidisciplinario en formación, con motivación pero con **brechas en experiencia técnica**.
        
    - Colaboración limitada por la carga académica y horarios.
        
- **Posible estado SEMAT**: _Formado -> Colaborando (con dificultades)_.
    

---

## 7. Modo de Trabajo

- **Metodología usada**: _No especificada_ en la información actual.
    
- **Estado actual**:
    
    - Se sabe que hubo **flujo de trabajo desincronizado** y problemas de coordinación.
        
    - **ESPECIFICAR** si se aplicó alguna metodología formal (Scrum, Kanban, cascada, etc.).
        
- **Posible estado SEMAT**: _Iniciado_.
    

**INFORMACIÓN IMPORTANTE QUE FALTA:** se requiere precisar si el equipo utilizó alguna metodología o práctica de gestión (ej. reuniones de seguimiento, backlog, tableros de tareas, etc.).

---

# Resumen de Estados

| Alpha           | Estado actual aproximado                 |
| --------------- | ---------------------------------------- |
| Oportunidad     | Clarificada – Viable                     |
| Stakeholders    | Reconocidos – Representados              |
| Requisitos      | Establecidos – Parcialmente Cumplidos    |
| Software System | Demostrado – Operativo (versión inicial) |
| Trabajo         | Iniciado – Coordinado (limitado)         |
| Equipo          | Formado – Colaborando (con dificultades) |
| Modo de Trabajo | Iniciado (información incompleta)        |

---

Este mapeo inicial permite **evaluar el estado del proyecto bajo SEMAT** y sirve de base para identificar áreas de mejora:

- **Requisitos**: validar completamente criterios de éxito en entorno real.
    
- **Trabajo y Equipo**: mejorar sincronización y distribución de tareas.
    
- **Modo de trabajo**: documentar y aplicar una metodología clara.
    

---


# Identificación de Alphas prioritarios
En la evaluación realizada, se determinó que los Alphas más prioritarios para nuestro equipo son “Forma de Trabajo” y “Sistema de Software”, dado que ambos inciden directamente en la coordinación del equipo y en la construcción del producto final.

## Modo de Trabajo:
Actualmente, nuestro equipo presenta una forma de trabajo que aún requiere consolidarse. La entrada de nuevos miembros y la salida de algunos integrantes han generado cierta inestabilidad en la dinámica de colaboración. Para alcanzar el siguiente estado en este Alpha, es necesario implementar medidas concretas como:

- Definición de reglas claras de colaboración, que incluyan metodologías ágiles de trabajo (Scrum/Kanban) y reuniones periódicas de seguimiento.

- Asignación de roles y responsabilidades específicas, evitando solapamientos y asegurando un flujo de trabajo ordenado.

- (Idealmente) Herramientas de gestión centralizadas (por ejemplo, Trello, Jira o Notion), que permitan dar visibilidad al progreso de tareas y detectar bloqueos de manera temprana.

## Sistema de Software:
El avance del sistema de software es prioritario porque constituye el entregable principal del proyecto. Si bien se cuenta con una base funcional, se requiere mayor robustez y avance hacia un prototipo consolidado. Para lograr el siguiente estado, se plantean las siguientes medidas operacionales:

- Definir un roadmap técnico claro, priorizando los módulos críticos y asegurando que cada iteración agregue valor funcional al sistema.

- Establecer revisiones de código periódicas, que permitan mantener la calidad del software y garantizar estándares de programación.

En conclusión, al fortalecer la Forma de Trabajo, aseguramos un equipo cohesionado y eficiente; mientras que al priorizar el Sistema de Software, garantizamos la entrega de un producto que cumpla los objetivos del proyecto.

---

# Riesgos Identificados
A continuación, se presenta el principal riesgo detectado en el proyecto, evaluado según impacto, probabilidad y medidas de mitigación:
- Riesgo:
     - Discordancia del equipo por entrada de nuevos miembros y salida de integrantes previos.
- Objetivo afectado:
     - Coordinación de tareas, cumplimiento de plazos, calidad del producto.
- Impacto:
     - Alto
- Probabilidad:
     - Alta
- Medidas de mitigación:
     - Establecer objetivos claros como grupo.
     - Dividir correctamente las tareas según capacidades.
     - Monitorear constantemente el flujo de trabajo.
     - Reuniones periódicas para retroalimentación.

Este riesgo tiene una alta exposición ya que la combinación de impacto alto y probabilidad alta lo convierte en un factor crítico. Si no se mitiga, puede afectar de manera directa el avance del proyecto, la calidad del sistema de software y la cohesión del equipo.
