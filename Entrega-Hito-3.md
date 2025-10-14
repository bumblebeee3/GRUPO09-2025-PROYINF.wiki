### **Historia seleccionada** - [HU 10](https://github.com/frkalejandro/GRUPO09-2025-PROYINF/issues/10)
> **Como** alumno, **quiero** visualizar gráficos de mis resultados en base a tipos de preguntas (etiquetas), **para** identificar en qué áreas tengo mejor o peor rendimiento.  
> Además, quiero ver mi evolución en el tiempo mediante gráficos comparativos.

### **Por qué se eligió esta HU**
Esta historia se escogió porque:
- **Aporta valor directo al alumno:** le permite conocer en qué temas falla más y cómo ha mejorado con el tiempo.  
- **Usa datos que ya existen:** aprovecha los resultados de ensayos guardados en la base de datos (`results`, `results_detail`, `student_exams`).  
- **No requiere cambios grandes:** solo se agregan endpoints de consulta y un componente de visualización.  
- **Mejora la experiencia de usuario:** añade una vista visual y práctica dentro de la plataforma.

---

### **Tareas desarrolladas**
| Nº | Tarea | Qué se hizo | Estado |
|----|--------|--------------|---------|
| 1 | Crear endpoint `/api/tag-stats/:student_email` | Devuelve aciertos y errores agrupados por etiquetas y materia. | Listo|
| 2 | Crear endpoint `/api/score-timeseries/:student_email` | Devuelve la evolución del puntaje del alumno en el tiempo. | Listo|
| 3 | Actualizar base de datos | Se agregó la tabla `results_detail` con los campos necesarios para etiquetas. | Listo|
| 4 | Crear componente `ResultadosGraficos.js` | Muestra gráficos de barras (por etiqueta) y línea (por tiempo) con filtros por materia. | Listo|
| 5 | Integrar con ensayos del alumno | Los resultados ahora se guardan con detalle por etiqueta. | Listo|

---

## Diseño de Pruebas Unitarias

El objetivo es **probar los endpoints** del backend de forma individual (nivel *unitario*), usando Python con el módulo `unittest`.  
Cada prueba se conectará al servidor, enviará una solicitud HTTP, y verificará que la respuesta sea la esperada.

Se seleccionaron **2 endpoints** del sistema, con **2 casos de prueba para cada uno** (total: 4 pruebas).

---

### Endpoint 1: `GET /api/tag-stats/:student_email[?subject=...]`

**Descripción:**  
Devuelve, por etiqueta (tag), el número de aciertos (`correct`), errores (`wrong`), total (`total`) y la precisión (`accuracy`) del alumno.  
> Nota: `accuracy` puede venir con decimales (redondeo a 2). Algunos valores numéricos pueden llegar como string; el oráculo de prueba castea a `int/float`.

#### Caso E1.1 – Alumno con datos válidos
| Elemento | Descripción |
|---|---|
| **Entrada** | `student_email=test.alumno@example.com` y `subject=matematica` |
| **Contexto** | El alumno respondió preguntas con etiquetas `algebra` y `geometria`. En `algebra` acertó todas; en `geometria` falló todas. |
| **Salida esperada** | Lista con 2 objetos: <br>• `algebra`: `{correct:1, wrong:0, total:1, accuracy≈100.00}` <br>• `geometria`: `{correct:0, wrong:1, total:1, accuracy≈0.00}` <br>*(Los numéricos pueden venir como string; el oráculo castea a int/float.)* |
| **Criterio de éxito** | HTTP **200 OK**; respuesta tipo **lista**; `accuracy ∈ [0,100]` (tolerancia por redondeo). |

#### Caso E1.2 – Alumno sin resultados en esa materia
| Elemento | Descripción |
|---|---|
| **Entrada** | `student_email=test.alumno@example.com` y `subject=historia` |
| **Contexto** | No hay respuestas guardadas de `historia` para ese alumno. |
| **Salida esperada** | Lista vacía `[]`. |
| **Criterio de éxito** | HTTP **200 OK**; respuesta vacía; sin error. |


---

### Endpoint 2: `GET /api/score-timeseries/:student_email`

**Descripción:**  
Devuelve la evolución del puntaje del alumno en el tiempo. Cada elemento es `{created_at, subject, score}` y la lista se **ordena por `created_at` ascendente**.

#### Clases de equivalencia
- Alumno con ensayos registrados.
- Alumno sin ensayos.

#### Valores frontera
- Un solo ensayo (lista de tamaño 1).  
- Dos o más ensayos (verificar orden temporal ascendente).

#### Caso E2.1 – Alumno con dos ensayos
| Elemento | Descripción |
|---|---|
| **Entrada** | `student_email=test.alumno@example.com` |
| **Contexto** | Tiene dos ensayos en `matematica` con puntajes 50 y 80 en fechas distintas. |
| **Salida esperada** | Lista con ≥2 objetos `{created_at, subject, score}`, **ordenados por `created_at` ascendente** (el primero es el más antiguo). |
| **Criterio de éxito** | HTTP **200 OK**; lista con al menos 2 elementos para `matematica`; orden temporal correcto. |

#### Caso E2.2 – Alumno sin ensayos
| Elemento | Descripción |
|---|---|
| **Entrada** | `student_email=no.data@example.com` |
| **Contexto** | Alumno inexistente o sin ensayos guardados. |
| **Salida esperada** | `[]` |
| **Criterio de éxito** | HTTP **200 OK**; respuesta vacía; sin error. |
---

### Observaciones generales
- Cada prueba se ejecutará usando Python y el módulo `unittest`.
- Se crearán clases de prueba separadas:  
  - `TestTagStats` -> para `/api/tag-stats`  
  - `TestScoreTimeseries` -> para `/api/score-timeseries`
- Se usarán los métodos `setUpClass()` y `tearDownClass()` para preparar datos de prueba y limpiar la base después.
- Las capturas de los resultados de las pruebas se guardarán en la carpeta `tests/` del repositorio.

---

## Cómo ejecutar las pruebas (tests)

> Requisitos previos:
> - Backend corriendo en `http://localhost:5000` (o define `API_BASE_URL`).
> - Base de datos accesible (PostgreSQL del proyecto).
> - Python 3.8+ instalado.

### 1) Levantar el backend
  ```bash
  cd backend
  npm install
  cd ..
  docker compose up -d --build
  ```
### 2) Preparar el entorno de pruebas}
  ```bash
  cd tests
  .venv\Scripts\activate #Windows
  pip install -r requirements.txt
  ```
### 3) Ejecutar
  ```bash
  python -m unittest -v

  ```
---

 ## Código desarrollado
[Tests (código fuente)](https://github.com/frkalejandro/GRUPO09-2025-PROYINF/tree/main/tests)

---

## Resultado de las pruebas
![](https://github.com/user-attachments/assets/e2adf7b8-0ddf-41fe-bcf7-a52b2bcfa6fc)
