## **Nueva Estimación de HUs usando Planning Poker**

### **Escala Revisada de Story Points**
Basándonos en la experiencia acumulada durante los hitos anteriores, proponemos la siguiente escala:

```
1: Tarea trivial, esfuerzo mínimo (< 1 día)
2: Esfuerzo leve, complejidad baja (1-2 días)
3: Esfuerzo moderado, requiere análisis (3-4 días)
5: Esfuerzo alto, complejidad media (5-7 días)
8: Esfuerzo muy alto, alta complejidad o incertidumbre (8-12 días)
11: Esfuerzo extremo, máxima complejidad o dependencias críticas (> 2 semanas)
```

### **Nueva Estimación de las 5 HUs**

| Historia de Usuario | Estimación Hito 2 | **Nueva Estimación** | Justificación del Cambio |
|---------------------|-------------------|----------------------|--------------------------|
| **HU7** - Carga datos MINEDUC | 5 | **8** | Mayor complejidad identificada en manejo de datos oficiales, validaciones estrictas y formatos heterogéneos |
| **HU8** - Carga ensayos previos | 5 | **5** | Se mantiene - complejidad similar a HU10 ya implementada |
| **HU9** - Gestión preguntas libres | 3 | **5** | Requiere motor de evaluación más complejo del anticipado |
| **HU10** - Evaluación con gráficos | 5 | **3** | Reducida - experiencia en HU10 mostró menor complejidad técnica |
| **HU11** - Integración Google Classroom | 8 | **8** | Se mantiene - confirmada la alta complejidad durante implementación |

---

## **Análisis Comparativo y Justificación**

### **Cambios en la Escala de Estimación**
- **Se agregó el valor 11** a la escala para casos de extrema complejidad
- **Mayor granularidad** en los rangos inferiores (1, 2, 3)
- **Basado en experiencia real** del equipo tras implementar HU10 y HU11

### **Justificación de Cambios en Estimaciones Individuales**

**HU7 (5 → 8):**
- La experiencia con HU11 mostró que las integraciones con sistemas externos son más complejas
- Datos oficiales requieren mayor validación y procesamiento
- Nuevos requisitos de seguridad y privacidad identificados

**HU9 (3 → 5):**
- La implementación de HU10 reveló que los sistemas de evaluación requieren:
  - Mayor lógica de negocio
  - Validaciones complejas
  - Manejo de estados múltiples

**HU10 (5 → 3):**
- **Subestimada inicialmente** la complejidad
- **Sobrestimada** tras la experiencia práctica
- Componentes gráficos resultaron más simples de implementar

**HU11 (8 → 8):**
- **Estimación precisa** confirmada por la implementación
- Alta complejidad en autenticación OAuth2
- Manejo de sincronización asíncrona
- Integración con APIs externas

---

## **Análisis de Precisión de Estimaciones del Hito 2**

### **Evaluación Cuantitativa**
```
HUs estimadas en Hito 2: 5 HUs
HUs implementadas: 2 HUs (HU10, HU11)
Tasa de implementación: 40%

Precisión de estimación:
- HU10: Sobreestimada en 40% (5 vs 3 real)
- HU11: Precisión 100% (8 vs 8 real)
```

### **Factores que Afectaron la Precisión**

**Subestimación Ocurrió En:**
- Complejidad técnica de integraciones (HU11)
- Dependencias externas no consideradas
- Requisitos de seguridad adicionales

**Sobreestimación Ocurrió En:**
- Componentes de UI/gráficos (HU10)
- Funcionalidades con librerías maduras
- Tareas con documentación amplia

### **Lecciones Aprendidas**

1. **Las integraciones con sistemas externos** son consistentemente más complejas de lo esperado
2. **Los componentes de visualización** suelen ser más simples una vez dominadas las librerías
3. **La experiencia práctica** mejora significativamente la precisión de estimaciones futuras
4. **El factor "incertidumbre"** debe ponderarse más en estimaciones iniciales

### **Recomendaciones para Futuras Estimaciones**

1. **Incluir buffer de riesgo** para integraciones con APIs externas
2. **Realizar spikes técnicos** antes de estimar funcionalidades complejas
3. **Revisar estimaciones** tras cada hito basándose en velocidad real del equipo
4. **Documentar supuestos** detrás de cada estimación para facilitar revisiones

---

**Conclusión:** La experiencia práctica demostró que el equipo tiende a subestimar integraciones externas y sobreestimar componentes de UI. La nueva escala y estimaciones reflejan mejor el conocimiento adquirido, mejorando la precisión predictiva para los siguientes hitos.