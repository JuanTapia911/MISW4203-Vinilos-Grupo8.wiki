# Retrospectiva Sprint 1

**Equipo:** Team8
**Sprint:** Sprint 1  
**Historias trabajadas:**  
- HU01: Consultar listado de álbumes  
- HU02: Consultar detalle de álbum  

---

## ¿Qué salió bien?

- Se logró implementar funcionalmente las historias HU01 y HU02, incluyendo el consumo de servicios desde la API REST.
- Se respetó el patrón arquitectónico MVVM, con separación de responsabilidades entre vista, ViewModel y repositorios.
- Se realizó al menos un caso de prueba automatizado que fue ejecutado exitosamente utilizando Espresso.
- Se mantuvo comunicación fluida entre los miembros del equipo y se utilizaron issues y ramas con GitFlow como esquema de trabajo.

---

## ¿Qué se puede mejorar?

A partir de la revisión y autoevaluación del equipo, se identificaron los siguientes puntos de mejora:

1. **Distribución y documentación del trabajo de pruebas**
   - No se especificó claramente en la estrategia de pruebas qué miembro del equipo se encargaría de implementar los distintos casos de prueba.
   - La estrategia de pruebas, aunque bien estructurada, no se vinculó directamente a tareas asignadas ni al tablero de actividades.

2. **Cobertura de pruebas insuficiente**
   - Solo se desarrolló un caso de prueba automatizado para una de las historias, y por tanto no se logró cumplir con el criterio de cobertura esperada.
   - No se reportaron los resultados obtenidos durante la ejecución de las pruebas.

3. **Problemas en la entrega técnica del código**
   - El código de la versión entregada no se encontraba en la rama principal (`main`) sino en una rama alternativa (`version1`).
   - El APK no fue incluido en el repositorio.

4. **README incompleto**
   - El archivo `README.md` no incluía las instrucciones necesarias para compilar e instalar la aplicación de forma local.

---

## ¿Qué vamos a hacer diferente en el próximo sprint?

- Garantizar que el código final se integre a la rama `main` y se etiquete como `release`.
- Subir el APK de la aplicación en el repositorio al final del sprint.
- Mejorar la cobertura de pruebas automatizadas incluyendo al menos un caso para cada historia de usuario implementada.
- Asignar explícitamente la responsabilidad del desarrollo de pruebas a miembros del equipo en los issues y el tablero de tareas.
- Reportar los resultados de la ejecución de pruebas y de los defectos detectados en el repositorio como parte del entregable.
- Asegurar que el archivo `README.md` esté completo, con instrucciones claras y validadas para construir el proyecto de manera local.

---

## Conclusión

El Sprint 1 representó un avance importante en términos de organización del equipo, implementación inicial y uso de la arquitectura propuesta. Sin embargo, aspectos técnicos claves como pruebas, documentación de resultados y entrega adecuada deben reforzarse. El equipo se compromete a aplicar estos aprendizajes en el Sprint 2.

