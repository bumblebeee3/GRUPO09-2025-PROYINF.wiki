## Resultados de la inspección

Luego de realizar la inspección usando Sonarqube obtuvimos el siguiente resultado respecto a la calidad de nuestro proyecto:

![alt](https://github.com/user-attachments/assets/220be3db-c11f-49bc-87b3-0c8f80015bc7)

Estos números reflejan que, aunque el proyecto no presenta vulnerabilidades de seguridad ni problemas graves de duplicación o estructura, sí contiene issues de confiabilidad y mantenibilidad que podrían generar errores en tiempo de ejecución o dificultar el mantenimiento futuro del código.

En particular, los 39 issues de Reliability se deben principalmente a problemas como variables no definidas, props sin validar, o funciones utilizadas incorrectamente en componentes React. Por otra parte, los issues de Maintainability (69 en total) corresponden mayoritariamente a variables no usadas, código redundante y pequeñas inconsistencias típicas del trabajo incremental.

### Quality Issue 1 — Falta de validación del prop volver en AlumnosPage.js


Reporte de SonarCloud:

```
'volver' is missing in props validation

```

<img width="743" height="267" alt="image" src="https://github.com/user-attachments/assets/89ba36b6-bba7-47c3-ae0e-395199bc931c" />
<img width="1039" height="629" alt="image" src="https://github.com/user-attachments/assets/c63a0011-5af3-4ce5-8ae1-e4adc28271ae" />

SonarQube detectó que el componente AlumnosPage.js recibe un callback externo (volver) sin validar su tipo mediante PropTypes. Esto podría derivar en un error de ejecución si el prop no es una función válida.

### Quality Issue 2 — Complejidad Cognitiva elevada en la función App() (Maintainability)

SonarQube identificó un segundo quality issue crítico en el archivo frontend/src/App.js, indicando que la función principal del componente excede el límite recomendado de complejidad cognitiva. El mensaje entregado por la herramienta fue:

```
Refactor this function to reduce its Cognitive Complexity from 19 to the 15 allowed

```

<img width="630" height="210" alt="image" src="https://github.com/user-attachments/assets/ca896a58-a473-4a90-aa7d-7de256ed2038" />
<img width="1028" height="585" alt="image" src="https://github.com/user-attachments/assets/64207062-cd96-4b58-bfd5-44760742a35c" />

 El archivo App.js contenía una función principal con múltiples condicionales, rutas, roles y control manual del flujo, lo que genera un alto nivel de complejidad cognitiva.

---

## Recomendaciones para la mejora del código

SonarCloud entrega recomendaciones explícitas para abordar estos problemas, las cuales fueron consideradas en la corrección:

### Para el issue 1 — Validación de props (volver)

Sonar recomienda declarar todos los props y sus tipos mediante PropTypes, antes de utilizar el componente. Esto previene errores de ejecución y hace más claro el contrato del componente.

<img width="1097" height="657" alt="image" src="https://github.com/user-attachments/assets/42282917-77d3-4df8-bc7b-d3bf649ac307" />

