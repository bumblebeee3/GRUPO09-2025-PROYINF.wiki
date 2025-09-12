## Actores Relevantes y Diagrama de Contexto

### Actores

* **Estudiante**:

  * Rinde ensayos en línea.
  * Revisa resultados, gráficos de desempeño y retroalimentación.
  * Marca preguntas en blanco para practicarlas posteriormente.

* **Docente**:

  * Supervisa el progreso de los estudiantes.
  * Crea y administra ensayos.
  * Visualiza reportes detallados por estudiante o curso.
  * Sincroniza actividades con Google Classroom.

* **Visualizador de Reportes (Directivos / Institución)**:

  * Accede a informes globales e históricos.
  * Consulta gráficos agregados (por tipo de pregunta, evolución histórica, porcentajes de acierto).

* **Administrador del Sistema**:

  * Gestiona usuarios, roles y permisos.
  * Administra contenido y configuración de la plataforma.
  * Supervisa integraciones externas.

* **API Institucional**:

  * Provee información de usuarios y datos institucionales para validación.

* **Google Classroom**:

  * Permite sincronizar actividades, evaluaciones y resultados con los cursos de la institución.

* **Plataforma de Datos Abierta del Mineduc**:

  * Recibe carga de resultados históricos oficiales de los estudiantes para consolidación a nivel nacional.

---
### Diagrama de Contexto

![](https://i.imgur.com/86Ggcot.png)

---
### Interacciones principales

* **Estudiante ↔ Plataforma PAES**

  * Rinde ensayos en línea.
  * Marca preguntas en blanco.
  * Accede a resultados, gráficos y retroalimentación.

* **Docente ↔ Plataforma PAES**

  * Crea ensayos y administra preguntas.
  * Supervisa avances individuales y grupales.
  * Visualiza reportes y gráficos.
  * Sincroniza contenidos y actividades con Google Classroom.

* **Visualizador de Reportes ↔ Plataforma PAES**

  * Obtiene informes globales, históricos y gráficos de desempeño institucional.

* **Administrador del Sistema ↔ Plataforma PAES**

  * Gestiona usuarios, roles, permisos y configuraciones.
  * Supervisa integraciones con API Institucional, Google Classroom y Mineduc.

* **Plataforma PAES ↔ API Institucional**

  * Valida usuarios y obtiene datos de matrícula, cursos y perfiles.

* **Plataforma PAES ↔ Google Classroom**

  * Sincroniza ensayos, actividades y resultados con cursos de la institución.

* **Plataforma PAES ↔ Plataforma de Datos Abierta del Mineduc**

  * Carga de resultados oficiales históricos para consolidación nacional.


---