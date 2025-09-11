En esta sección se presentan los riesgos detectados a lo largo del desarrollo del proyecto. Estos riesgos reflejan posibles dificultades que, de no gestionarse de manera correcta, podrían comprometer los objetivos y la calidad del proyecto. Con el fin de anticipar y reducir su impacto, se realizó un análisis detallado que permitió reconocer los factores más relevantes y definir medidas de mitigación orientadas a asegurar la continuidad y el éxito del trabajo en curso.

# Riesgos identificados para el proyecto

---

## 1. Metodología de análisis
Los riesgos se evaluaron considerando:  
- **Impacto** sobre los objetivos del proyecto (Alto, Medio, Bajo).  
- **Probabilidad** de ocurrencia (Alta, Media, Baja).  
- **Exposición** = Impacto x Probabilidad (escala 1–9).  
- **Estado**: No activo / Activo no mitigado / Activo mitigado.  

---

## 2. Listado de riesgos

### Riesgo 1: Discordancia del equipo por cambios de integrantes (**más importante**)
- **Objetivo afectado**: coordinación de tareas, cumplimiento de plazos, calidad del producto.  
- **Impacto**: Alto  
- **Probabilidad**: Alta  
- **Exposición**: 9 (**crítico**)  
- **Medida de mitigación**: establecer reuniones semanales obligatorias para mantener a todos alineados.  
- **Estado**: Activo – mitigado parcialmente.  

---

### Riesgo 2: Escalabilidad insuficiente en picos de uso (≥10k estudiantes)
- **Objetivo afectado**: estabilidad en la rendición de ensayos.  
- **Impacto**: Alto  
- **Probabilidad**: Alta  
- **Exposición**: 9 (**crítico**)  
- **Medida de mitigación**: realizar pruebas de carga y ajustar el escalado automático en la nube.  
- **Estado**: Activo – no mitigado.  

---

### Riesgo 3: Integración incompleta con APIs institucionales SIP
- **Objetivo afectado**: autenticación y sincronización de datos.  
- **Impacto**: Alto  
- **Probabilidad**: Media  
- **Exposición**: 6  
- **Medida de mitigación**: usar datos simulados (mocks) mientras se completa la integración real.  
- **Estado**: Activo – no mitigado.  

---

### Riesgo 4: Brechas técnicas del equipo
- **Objetivo afectado**: calidad del software y tiempos de entrega.  
- **Impacto**: Medio  
- **Probabilidad**: Alta  
- **Exposición**: 6  
- **Medida de mitigación**: realizar pequeñas capacitaciones internas en tecnologías críticas.  
- **Estado**: Activo – mitigado.  

---

### Riesgo 5: Falta de criterios de accesibilidad
- **Objetivo afectado**: usabilidad de la plataforma por estudiantes/docentes.  
- **Impacto**: Medio  
- **Probabilidad**: Media  
- **Exposición**: 4  
- **Medida de mitigación**: aplicar una revisión básica con herramientas automáticas como Lighthouse.  
- **Estado**: No activo.  

---

## 3. Orden de Riesgos por Impacto x Ocurrencia 

1. **Discordancia del equipo por entrada/salida de integrantes**  
2. **Escalabilidad insuficiente en picos de uso**  
3. **Integración incompleta con APIs institucionales SIP**  
4. **Brechas técnicas del equipo**  
5. **Falta de criterios de accesibilidad**  