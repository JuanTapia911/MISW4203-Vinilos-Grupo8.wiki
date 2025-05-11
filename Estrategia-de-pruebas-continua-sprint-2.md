## 1. Aplicación bajo prueba
### 1.1 Nombre de la aplicación
La aplicación bajo pruebas es Vinilos móvil.
### 1.2 Versión de la aplicación: 0.0.0
### 1.3 Descripción
La aplicación móvil Vinilos es un cliente Android desarrollado en Kotlin, que permite a los usuarios consultar, crear y explorar información relacionada con álbumes, artistas, tracks y coleccionistas musicales. Esta aplicación consume una API REST existente provista por una aplicación web, y sigue el patrón arquitectónico MVVM.
### 1.4 Listado de funcionalidades
A continuación se enumeran las funcionalidades implementadas y bajo prueba en la iteración 1, correspondientes a las historias de usuario 1 a 8:

* Listado de álbumes
* Visualización del detalle de un álbum
* Creación de un nuevo álbum
* Listado de artistas
* Visualización del detalle de un artista
* Listado de coleccionistas
* Visualización del detalle de un coleccionista
* Adición de pistas (tracks) a un álbum
### 1.5 Diagrama de arquitectura
* Diagrama de clases
![diagrama_clases](https://github.com/user-attachments/assets/2a2fa05b-c6b8-427b-8284-6e942bab17a6)
* Diagrama de paquetes
![diagrama_paquetes](https://github.com/user-attachments/assets/c65b0676-c1a8-46b2-b466-f800dc25caea)
* Diagrama de componentes
![diagrama_componentes](https://github.com/user-attachments/assets/91af55af-5e3f-4bbb-ba0a-003734dfe341)
* Modelo GUI
![GUI](https://github.com/user-attachments/assets/c476eee9-4c17-4292-8100-0b92ec965614)


## 2 Contexto de la estrategia de pruebas
### 2.1 Objetivo de la Estrategia

Esta estrategia tiene como objetivo garantizar la calidad funcional y técnica de la aplicación móvil **Vinilos**, alineándose con los principios de **pruebas continuas** dentro del desarrollo ágil. Asegura que las historias de usuario implementadas en la iteración 1 se comporten según lo esperado, y que la calidad se mantenga durante el ciclo de desarrollo.

El equipo está conformado por **4 integrantes**, con una disponibilidad estimada de **6 horas semanales por integrante**, lo que da un total de **24 horas semanales** para desarrollo y pruebas. Este tiempo se distribuye entre diseño, codificación, ejecución de pruebas, revisión de código y documentación.

---
### 2.2 Duración de la iteración de pruebas
2 semanas por sprint, se realizan pruebas conforme se realiza el desarrollo.
### 2.3 Presupuesto de pruebas
#### 2.3.1 Recursos Humanos
Ingeniero de pruebas en Espresso: 8 horas por semana para la automatización de pruebas.
#### 2.3.2 Recursos computacionales
5 horas de recursos computacionales propios.
#### 2.3.3 Recursos Económicos para la contratación de servicios/personal

### 2.4 TNT (Técnicas, Niveles y Tipos de pruebas)

Caso de prueba | Técnica | Nivel | Tipo de prueba
-- | -- | -- | --
Verificar listado de álbumes | Caja negra | Integración | E2E Manual / Automat.
Mostrar detalles de un álbum | Caja negra | Integración | E2E Manual / Automat.
Crear un nuevo álbum | Caja negra | Integración | E2E Manual / Automat.
Listar artistas | Caja negra | Integración | E2E Manual / Automat.
Ver detalle de artista | Caja negra | Integración | E2E Manual / Automat.
Listar coleccionistas | Caja negra | Integración | E2E Manual / Automat.
Ver detalle de coleccionista | Caja negra | Integración | E2E Manual / Automat.
Agregar pista a un álbum | Caja negra | Integración | E2E Manual / Automat.

#### 2.4.1 Tipos de pruebas incluidas:

| Tipo de Prueba           | Descripción                                                                 | Herramientas                           |
|--------------------------|-----------------------------------------------------------------------------|----------------------------------------|
| E2E Manual               | Verifica flujos de usuario completos, desde la UI hasta la respuesta de la API. | Android Emulator, Dispositivo físico   |
| E2E Automatizada         | Ejecuta escenarios completos de UI de forma automatizada.                  | Espresso, JUnit                        |
| Funcional (Unitarias de UI) | Valida componentes específicos como ViewModels y lógica de presentación.   | Espresso, JUnit                        |

---

### 2.5 Alcance de la estrategia

Esta estrategia cubre las historias de usuario del 1 al 8 implementadas en la iteración 1. Todas las funcionalidades están sujetas a pruebas manuales y pruebas automatizadas E2E.

Cada historia incluye:
- Escenarios normales (happy path)
- Escenarios de borde o fallos
- Validaciones visuales en UI
- Validación de respuestas de la API REST

---

### 2.6. Proceso de pruebas

1. **Diseño de casos de prueba** por historia de usuario  
2. **Implementación de pruebas automatizadas** con Espresso  
3. **Ejecución en emuladores y dispositivos reales (API 21+)**  
4. **Registro de errores** como issues en GitHub  
5. **Revisión de código y verificación por pares**  
6. **Análisis de resultados** y documentación continua  

---

### 2.7 Diagrama del flujo de pruebas

![flujo_pruebas](https://github.com/user-attachments/assets/5b0e9f1c-f95b-475b-9569-e40005eb8f77)

### 2.8 Evidencia de pruebas

- Capturas de pantalla por cada escenario probado  
- Logs de ejecución (automatizadas)  
- Issues documentados con etiquetas `bug`, `E2E`, `UI`  
- Checklist de verificación por historia  

---

### 2.9 Entorno de pruebas

- Sistema operativo: Android Lollipop (API 21+) o superior  
- Emuladores configurados con resoluciones variadas (360dp, 480dp)  
- Dispositivos físicos: Xiaomi Redmi, Samsung A20, etc.  
- Base de datos: Consumo de API REST existente (sin almacenamiento local)  

---

### 2.10 Estimación de esfuerzo

| Actividad                          | Tiempo estimado por integrante (h/semana) | Total equipo (h/semana) |
|-----------------------------------|------------------------------------------|--------------------------|
| Diseño y codificación de pruebas  | 2 h                                      | 8 h                      |
| Ejecución de pruebas manuales     | 2 h                                      | 8 h                      |
| Automatización con Espresso       | 1 h                                      | 4 h                      |
| Registro y análisis de resultados | 1 h                                      | 4 h                      |

### 2.11 Inventario de Casos de Prueba

| Historia de Usuario              | Caso de prueba                            | Tipo           | Resultado Esperado                                 |
|----------------------------------|-------------------------------------------|----------------|----------------------------------------------------|
| 1. Listar álbumes                | Verificar que se muestren los álbumes     | Manual / Auto  | Lista de álbumes cargada desde la API             |
| 2. Ver detalle de álbum          | Mostrar detalles del álbum seleccionado   | Manual / Auto  | Datos correctos del álbum visibles                |
| 3. Crear álbum                   | Completar formulario y crear álbum        | Manual / Auto  | API responde con éxito, álbum aparece en lista    |
| 4. Listar artistas               | Cargar y mostrar artistas                 | Manual / Auto  | Lista visible con nombre y fecha de nacimiento    |
| 5. Ver detalle de artista        | Mostrar datos del artista                 | Manual / Auto  | Info completa visible en el detalle               |
| 6. Listar coleccionistas         | Mostrar lista de coleccionistas           | Manual / Auto  | Datos cargados correctamente                      |
| 7. Ver detalle de coleccionista  | Ver detalle seleccionado                  | Manual / Auto  | Datos coinciden con el coleccionista elegido      |
| 8. Agregar pistas a álbum        | Agregar pista a álbum                     | Manual / Auto  | La pista aparece en el listado del álbum          |  

Esta estrategia será revisada y ajustada de forma iterativa a medida que se implementen nuevas funcionalidades o se descubran riesgos adicionales.



# 3.0 Estrategia Técnica de Pruebas - Sprint 2

## Objetivo

Garantizar la calidad funcional y no funcional de las historias de usuario desarrolladas durante el Sprint 2 mediante una combinación de pruebas manuales, pruebas automatizadas E2E y validaciones de desempeño.

---

## 3.1. Funcionalidades a probar

| Historia de Usuario | Funcionalidad | Tipo de Prueba | Responsable |
|---------------------|---------------|----------------|-------------|
| HU01 - Listado de álbumes         | Ver artistas desde API      | E2E y unitaria   | Alberto Silva    |
| HU02 - Detalle de álbum           | Ver información detallada   | E2E              | Alberto Silva    |
| HU03 - Listado de artistas        | Ver artistas desde API      | E2E y unitaria   | Juan Tapia       |
| HU04 - Detalle de artista         | Ver información detallada   | E2E              | Alberto Silva    |
| HU05 - Listado de coleccionistas  | Ver coleccionistas          | E2E y unitaria   | Sergio Gelvez    |

---

## 3.2. Distribución del trabajo

| Actividad                                    | Responsable | Fecha estimada |
|----------------------------------------------|-------------|----------------|
| Implementación de pruebas E2E HU01           | Alberto Silva    | 27 de mayo     |
| Implementación de pruebas E2E HU02           | Alberto Silva    | 27 de mayo     |
| Implementación de pruebas E2E HU03           | Juan Tapia       | 11 de mayo     |
| Implementación de pruebas E2E HU04           | Alberto Silva    | 11 de mayo     |
| Implementación de pruebas E2E HU05           | Sergio Gelvez    | 11 de mayo     |
| Pruebas manuales de validación funcional     | Nestor Martinez  | En cada entrega|
| Registro de resultados y evidencias          | Juan Tapia       | En cada entrega|

---

## 3.3. Herramientas

- **Framework E2E:** Espresso (UI Testing)
- **Lenguaje:** Kotlin
- **Gestión de pruebas:** GitHub Issues, checklist en tablero Kanban
- **Captura de resultados:** Pantallazos desde Android Studio, logs en consola
- **Dispositivos de prueba(por definir):**  
  - Samsung J7 (Android 6.0)  
  - Xiaomi Redmi Note 9 (Android 10)  
  - Moto G7 (Android 9)

---

## 3.6. Análisis de desempeño (Sprint 2)

Durante este sprint, se aplicará perfilamiento con Android Studio Profiler para medir:
- Tiempo de respuesta al consumir API
- Uso de memoria durante scrolls largos en listas
- Eventos que puedan provocar ANRs

---

## 3.7. Reporte de errores y resultados

Todos los errores encontrados se reportarán como **issues** en el repositorio con las etiquetas:
- `bug`
- `pruebas`
- `sprint2`

Los resultados se consolidarán en un documento de evidencias con capturas de pantalla y estado de ejecución por historia.

---

## 3.8. Criterios de aceptación

- Cada HU del Sprint debe tener **al menos un caso E2E automatizado** y ejecutado.
- Todos los casos deben probarse en al menos **un dispositivo físico**.
- Los defectos deben estar reportados y relacionados al HU correspondiente.

