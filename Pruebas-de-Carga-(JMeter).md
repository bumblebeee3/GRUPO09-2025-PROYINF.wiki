## Prueba 1: “Bombardeo” de Logins (Smoke Test)

Esta prueba simula 5 usuarios intentando iniciar sesión repetidamente durante un período de carga muy ligera.
El objetivo es comprobar que el endpoint /login funciona correctamente y responde rápido bajo una carga mínima.

Resultado esperado:
Tiempo de respuesta promedio (ART) menor a 1 segundo, ya que es una request POST simple y el servidor corre de manera local.

Configuración de la prueba:

<img width="1105" height="395" alt="image" src="https://github.com/user-attachments/assets/fe42d207-1648-40eb-89e2-f871c2cac43a" />

Parámetros de la prueba:

- Usuarios (Threads): 5
- Ramp-up: 5 segundos
- Iteraciones: 5 por usuario
- Endpoint probado: /login
- Tipo de request: POST con JSON

Gráfico del Average Response Time a lo largo del plazo definido:

<img width="880" height="455" alt="1" src="https://github.com/user-attachments/assets/bcb9b3a2-d2e7-4576-a34c-950f5214dcbb" />


Justificación de resultados

Los resultados muestran que el ART se mantiene consistentemente bajo el límite esperado.
Esto confirma que el servidor maneja sin dificultad un volumen pequeño de intentos de login simultáneos.
No se observaron errores ni tiempos elevados, lo que indica correcto funcionamiento del endpoint bajo carga ligera.

## Prueba 2: “Carga Moderada” sobre Login + Students + Course Results

Esta prueba simula a 20 usuarios interactuando con tres rutas clave del backend:

- POST /login
- GET /api/students
- GET /api/course-results

El objetivo es evaluar si el servidor mantiene tiempos estables bajo uso típico de la plataforma.

Resultado esperado:

ART entre 200 y 800 ms, sin errores HTTP.

### Configuración de la prueba:

<img width="1114" height="433" alt="image" src="https://github.com/user-attachments/assets/38f2aaeb-f45a-4c0a-b607-b51b1a79d72a" />

### Parámetros de la prueba

- Threads: 20 usuarios simultáneos
- Ramp-up: 10 segundos
- Loop count: 10 ciclos

### Requests:
- Login (POST)
- Lista de alumnos (GET)
- Resultados del curso (GET)

### Gráfico del Average Response Time (ART)

<img width="880" height="455" alt="2" src="https://github.com/user-attachments/assets/a6829262-e6a2-481b-be76-24f6d702e135" />



Justificación de resultados

El gráfico muestra que el ART permanece dentro del rango esperado, con algunos picos naturales debido a la concurrencia, pero sin impactar negativamente la estabilidad del backend.
No se registraron errores y todos los endpoints respondieron correctamente.

Esto indica que el backend puede manejar al menos 20 usuarios concurrentes realizando operaciones típicas de la plataforma sin degradación importante.

##  Prueba 3: “Stress Test” (Máxima carga)

Esta prueba fue diseñada para determinar el límite de capacidad del backend.
Simula 100 usuarios enviando múltiples requests en un período corto, lo cual representa una carga muy superior a los escenarios realistas de la aplicación.

Resultado esperado:

- Incremento importante en tiempos de respuesta
- Posibilidad de errores HTTP
- Comportamiento degradado al superar la capacidad local del servidor

### Configuración de la prueba: 

<img width="1089" height="257" alt="image" src="https://github.com/user-attachments/assets/22f5bb4c-8cd4-48ab-a85e-32242ae4875e" />

Parámetros de la prueba
- Threads: 100 usuarios
- Ramp-up: 30 segundos
- Iteraciones: 5

### Requests probados:

- Login (POST)

<img width="1097" height="105" alt="image" src="https://github.com/user-attachments/assets/73373af8-1446-45d8-8975-ef0a238f352d" />

- Students (GET)

<img width="1074" height="94" alt="image" src="https://github.com/user-attachments/assets/8fda4d95-98eb-40af-b147-1ae306f5fd10" />

- Course Results (GET)

<img width="1097" height="101" alt="image" src="https://github.com/user-attachments/assets/c4a9bd7a-840a-469c-b3c6-91a243cd6e22" />



### Gráfico del Average Response Time (ART)

<img width="880" height="455" alt="3" src="https://github.com/user-attachments/assets/83b399fb-d010-46f1-81aa-d05113d4b665" />


# Justificación de resultados

## Prueba 1 - Login básico

En esta prueba, donde solo participaron cinco usuarios intentando iniciar sesión repetidamente, se esperaba que los tiempos de respuesta fueran muy bajos. Esto porque el login es una operación simple y el servidor corre de manera local, sin latencia ni procesos complejos de por medio.

Los resultados confirmaron estas expectativas. El tiempo promedio se mantuvo dentro del rango esperado y no hubo errores. La baja carga y la simplicidad del endpoint explican completamente por qué el desempeño fue óptimo.

## Prueba 2 - Carga Moderada sobre endpoints principales (20 usuarios concurrentes)

Para esta prueba, con veinte usuarios interactuando con tres rutas seguidas, se anticipaba un tiempo de respuesta moderado pero estable. Las operaciones probadas (login, obtención de estudiantes y resultados del curso) no son pesadas, por lo que el backend debería manejarlas sin mayor problema.

Al ejecutar la prueba, los tiempos se mantuvieron dentro de los valores esperados, con algunos picos aislados producto de la concurrencia, pero sin afectar la estabilidad general. Este comportamiento es coherente: la carga es mayor, pero sigue siendo razonable para un servidor local y para endpoints que no realizan cálculos complejos.

## Prueba 3 - Stress test con carga extrema

En la tercera prueba se utilizó un volumen muy alto: cien usuarios simultáneos realizando solicitudes repetidas, desde el principio se esperaba que los tiempos crecieran significativamente y que incluso aparecieran errores, esto porque el servidor local no está optimizado para manejar ese nivel de concurrencia y porque algunas operaciones, como obtener todos los estudiantes, pueden volverse costosas bajo una carga extrema.

Los resultados reflejaron exactamente este comportamiento, los tiempos aumentaron de forma notoria y pueden haberse presentado fallos dependiendo del equipo.