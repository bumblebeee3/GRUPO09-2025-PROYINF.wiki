## Resultados de la inspección

Para este hito se configuró una inspección automática utilizando SonarCloud junto a GitHub Actions, permitiendo analizar la calidad del código del proyecto en cada push a la rama principal.
La sección seleccionada para la inspección fue el frontend completo, ya que contiene la lógica interactiva, navegación, login, vistas y la mayor parte de los componentes React que estructuran la aplicación.

La ejecución de la inspección fue correcta y SonarCloud generó el siguiente análisis general del proyecto:

![alt](https://github.com/user-attachments/assets/220be3db-c11f-49bc-87b3-0c8f80015bc7)

Este análisis inicial evidenció que, aunque el proyecto no presenta problemas de seguridad, sí contiene issues significativos en las áreas de Reliability y Maintainability, los cuales fueron seleccionados para su revisión y corrección.

## Documentación y versionamiento de resultados de inspección

Todos los archivos y capturas utilizados en este hito están almacenados en: 

[/inspections/](url)

A continuación se describen los dos quality issues seleccionados, junto a su captura, severidad y explicación.

### Quality Issue 1 — Falta de validación del prop volver en AlumnosPage.js

**Archivo:** frontend/src/AlumnosPage.js

**Severidad:** Medium

**Categoría:** Reliability / Maintainability

SonarQube detectó que el componente recibe el prop volver sin validar su tipo mediante PropTypes.
El mensaje reportado fue:

<img width="743" height="267" alt="image" src="https://github.com/user-attachments/assets/89ba36b6-bba7-47c3-ae0e-395199bc931c" />
<img width="1039" height="629" alt="image" src="https://github.com/user-attachments/assets/c63a0011-5af3-4ce5-8ae1-e4adc28271ae" />

Este prop controla la navegación entre pantallas; si no se pasa correctamente, un llamado como volver() provocaría un error en tiempo de ejecución, afectando la confiabilidad del sistema.


### Quality Issue 2 — Complejidad Cognitiva elevada en la función App() (Maintainability)

**Archivo:** frontend/src/App.js

**Severidad:** High

**Categoría:** Maintainability

Este componente maneja login, registro, roles y navegación interna utilizando múltiples condiciones encadenadas (if (pagina === "...")), lo que lo convierte en una función difícil de entender y mantener.

SonarQube reportó:

```
Refactor this function to reduce its Cognitive Complexity from 19 to the 15 allowed

```

<img width="630" height="210" alt="image" src="https://github.com/user-attachments/assets/ca896a58-a473-4a90-aa7d-7de256ed2038" />
<img width="1028" height="585" alt="image" src="https://github.com/user-attachments/assets/64207062-cd96-4b58-bfd5-44760742a35c" />

 El archivo App.js contenía una función principal con múltiples condicionales, rutas, roles y control manual del flujo, lo que genera un alto nivel de complejidad cognitiva.

---

## Recomendaciones para la mejora del código
 *(Justificación técnica según SonarQube)*

### Recomendación para Issue 1 — Validación de props

SonarQube recomienda validar explícitamente los props en React mediante PropTypes.
Ejemplo de la documentación oficial:

<img width="1091" height="451" alt="image" src="https://github.com/user-attachments/assets/35fb649b-d8f9-4c84-869e-783583f39265" />
<img width="1077" height="487" alt="image" src="https://github.com/user-attachments/assets/399fe00d-86b0-4d2e-b8a5-599a3ea65f03" />

Aplicado a nuestro proyecto, volver debe declararse como función obligatoria para evitar fallos cuando se invoque.

Cómo será abordado:

- Se añadirá la validación explícita de PropTypes al componente AlumnosPage.
- Se documentarán los props críticos en los componentes que reciben callbacks.
- Se adoptará como estándar de desarrollo validar todos los props nuevos que afecten la navegación.

Esto evitará errores silenciosos y mejorará la confiabilidad del flujo de navegación en el futuro.

### Recomendación para Issue 2 — Reducción de complejidad cognitiva

SonarQube sugiere:

- dividir funciones grandes en funciones más pequeñas
- extraer condiciones complejas a funciones auxiliares
- reducir anidamiento usando early return
- eliminar duplicación de lógica
- nombrar funciones auxiliares para clarificar propósito

En App(), estas recomendaciones son totalmente pertinentes debido a su gran número de rutas, condicionales repetidos y lógica mixta de navegación y presentación.


<img width="1074" height="342" alt="image" src="https://github.com/user-attachments/assets/3233b80d-2050-4d34-bf7d-d71d3f2edad4" />

<img width="1071" height="416" alt="image" src="https://github.com/user-attachments/assets/6b0f8549-a0ae-4c18-8a10-309744ad931b" />

Cómo será abordado:

- Se creó una función auxiliar volverInicio() para eliminar la duplicación de callbacks.
- Se reorganizarán las condiciones de navegación para reducir el número de if.
- El componente será preparado para migrar progresivamente a una estructura de enrutamiento (React Router) en futuros hitos.
- Se eliminará lógica duplicada y se separarán responsabilidades de navegación y presentación.

Esto permitirá que la complejidad cognitiva disminuya a futuro y mejorará la mantenibilidad del frontend.

## Corrección de código

*(Solución implementada para cada issue)*

### Corrección Issue 1 — Validación del prop volver

```
import PropTypes from "prop-types";

AlumnosPage.propTypes = {
  volver: PropTypes.func.isRequired,
};
```
Esto garantiza que volver será siempre una función válida, evitando fallos de ejecución.

<img width="1503" height="608" alt="image" src="https://github.com/user-attachments/assets/faa17f3a-0407-49bb-bef4-5c43146d22b6" />


### Corrección Issue 2 — Reducción de la complejidad cognitiva en App()

Cambios aplicados:

<img width="1569" height="583" alt="image" src="https://github.com/user-attachments/assets/5b7b9bb4-8273-4e67-8822-190749755ac2" />


- Centralización de navegación en un diccionario (paginaComponents)
- Eliminación de duplicación de callbacks
- Creación de funciones auxiliares (volverInicio)
- Menor cantidad de decisiones lógicas
- Código más claro y mantenible

## Resultados de la re-inspección

Tras aplicar las correcciones se ejecutó una segunda inspección.
Los issues desaparecieron y SonarCloud confirmó una mejora en la mantenibilidad del proyecto.

<img width="1415" height="437" alt="image" src="https://github.com/user-attachments/assets/1844a8a5-aaee-4e4a-90d7-525db479ce7a" />

Resultado:
- 0 issues en los componentes corregidos
- mayor claridad en la navegación
- menor duplicación de código
- complejidad cognitiva por debajo del umbral permitido

