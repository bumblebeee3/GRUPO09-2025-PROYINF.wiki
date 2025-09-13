### **HU Prioritaria:** HU11 - Integración con Google Classroom
## Justificación

La historia de usuario seleccionada como mayor prioridad es la integración de la plataforma con Google Classroom, debido a su alto impacto en el negocio y en la experiencia del usuario. Esta funcionalidad permite a los docentes sincronizar automáticamente sus cursos y listas de alumnos, asignando ensayos directamente desde la plataforma, lo que reduce significativamente la carga administrativa y evita errores de duplicación de datos.

Desde la perspectiva del negocio:

- Optimización de procesos administrativos: los docentes no necesitan ingresar manualmente cursos ni alumnos.

- Mayor adopción de la plataforma: al integrarse con una herramienta ya utilizada, se incrementa la probabilidad de uso recurrente.

- Mejor seguimiento del aprendizaje: los resultados y ensayos se sincronizan automáticamente, permitiendo a los alumnos y docentes un registro confiable de la evolución.

- Escalabilidad: el sistema puede manejar grandes cantidades de cursos y alumnos sin requerir trabajo manual adicional.

---

## Descomposición en Tareas

Para implementar esta HU, se descompuso el trabajo en tareas específicas, lo que facilita la planificación, seguimiento y registro del progreso:

**1. Configuración OAuth 2.0:** Implementar la autenticación con Google Classroom para docentes, incluyendo permisos y tokens de acceso.

**2. Importación de cursos y alumnos:** Conectar con la API de Google Classroom y traer la lista de cursos, secciones y alumnos. Validar los datos para evitar duplicaciones.

**3. Vinculación de ensayos:** Asociar los ensayos de la plataforma a los cursos importados, asegurando la correspondencia correcta entre secciones y alumnos.

**4. Sincronización de calificaciones:** Implementar la actualización automática de resultados de los alumnos desde la plataforma hacia Google Classroom.

**5. Validación de datos:** Verificar duplicaciones, errores y consistencia de los registros importados y sincronizados.

**6. Pruebas unitarias:** Desarrollar pruebas para cada módulo de integración individualmente, asegurando que funcione correctamente.

**7. Pruebas de integración:** Probar el flujo completo desde la importación de cursos hasta la sincronización de resultados.

---

## Código 

```python
# Requisitos previos:
# pip install google-api-python-client google-auth-httplib2 google-auth-oauthlib

from google.oauth2.credentials import Credentials
from google_auth_oauthlib.flow import InstalledAppFlow
from googleapiclient.discovery import build

# Alcances necesarios para Classroom
SCOPES = [
    'https://www.googleapis.com/auth/classroom.courses.readonly',
    'https://www.googleapis.com/auth/classroom.rosters.readonly',
    'https://www.googleapis.com/auth/classroom.coursework.students'
]

def authenticate_google_classroom():
    """
    Autentica al usuario con Google Classroom usando OAuth 2.0
    """
    flow = InstalledAppFlow.from_client_secrets_file(
        'credentials.json', SCOPES)
    creds = flow.run_local_server(port=0)
    service = build('classroom', 'v1', credentials=creds)
    return service

def list_courses(service):
    """
    Lista todos los cursos del docente
    """
    results = service.courses().list(pageSize=10).execute()
    courses = results.get('courses', [])
    if not courses:
        print('No se encontraron cursos.')
        return []
    for course in courses:
        print(f"{course['id']} - {course['name']}")
    return courses

def list_students(service, course_id):
    """
    Lista todos los alumnos de un curso específico
    """
    results = service.courses().students().list(courseId=course_id).execute()
    students = results.get('students', [])
    if not students:
        print(f'No se encontraron alumnos en el curso {course_id}.')
        return []
    for student in students:
        profile = student['profile']
        print(f"{profile['id']} - {profile['name']['fullName']} - {profile['emailAddress']}")
    return students

def create_assignment(service, course_id, title, description):
    """
    Crea un ensayo/tarea en un curso específico
    """
    coursework = {
        'title': title,
        'description': description,
        'workType': 'ASSIGNMENT',
        'state': 'PUBLISHED',
        'dueDate': {
            'year': 2025,
            'month': 9,
            'day': 20
        },
        'dueTime': {
            'hours': 23,
            'minutes': 59
        }
    }
    created = service.courses().courseWork().create(
        courseId=course_id,
        body=coursework
    ).execute()
    print(f"Tarea creada: {created['title']} (ID: {created['id']})")
    return created

if __name__ == "__main__":
    # Autenticación
    service = authenticate_google_classroom()

    # Listar cursos
    courses = list_courses(service)
    if courses:
        # Seleccionamos el primer curso para pruebas
        course_id = courses[0]['id']

        # Listar alumnos del curso
        students = list_students(service, course_id)

        # Crear un ensayo/tarea
        create_assignment(service, course_id, 'Ensayo de Prueba', 'Este es un ensayo de ejemplo.')


```
