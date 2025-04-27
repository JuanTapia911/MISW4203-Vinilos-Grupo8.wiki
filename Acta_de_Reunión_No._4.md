# Acta de Reunión

**Fecha:** [Fecha de la Reunión]  
**Hora de Inicio:** 19:07  
**Participantes:** Néstor Andrés Martínez Vesga, Juan Tapia Barrios, Alberto Silva R, Sergio

---

## Temas Tratados

### 1. Configuración de entorno de desarrollo
- Emplear **Android API 22 (Lollipop 5.1)** para emuladores y proyectos.
- Uso de **Nexus 6** como dispositivo recomendado para emulación.
- Se recomienda iniciar proyectos con **Empty Activity** usando **Jetpack Compose** en lugar de XML.

### 2. Estrategia de Implementación
- Priorizar el desarrollo usando **Jetpack Compose** para evitar problemas de compatibilidad y facilitar el desarrollo.
- Se destacó que Compose tiene mejor documentación actualizada.
- Si se usan componentes XML, deben migrarse a Compose para uniformidad.

### 3. Estrategia de Pruebas
- Comenzar a construir la **estrategia de pruebas**.
- Documento de estrategia de pruebas disponible en carpeta de Google Drive compartida.

### 4. Gestión de ramas y Git Flow
- Implementar **Git Flow**:
  - Crear rama `develop` a partir de `main`.
  - Cada funcionalidad nueva debe ser trabajada en ramas tipo `feature/nombre`.
- Cuidar nomenclatura en las ramas para mantener orden.

### 5. Organización del Trabajo
- Dividir las 2 historias de usuario entre los 4 integrantes.
- Se recomienda usar **pair programming** para desarrollar las historias rápidamente.
- Cada miembro debe aprender a manejar interfaces en **Jetpack Compose** y trabajar bajo el patrón **MVVM**.

### 6. Backend de la aplicación
- Backend está en **Node.js**.
- Opciones para levantar el backend:
  - Localmente con Node.js instalado.
  - Usando contenedores Docker si es posible.

### 7. Recomendaciones generales
- Preparar el repositorio de manera correcta:
  - Crear **releases** en GitHub antes de las entregas.
  - Documentar en el README el uso de Jetpack Compose o XML en las vistas.
- Utilizar API 22 para asegurar compatibilidad con requerimientos mínimos del curso.

---

## Acuerdos

- **Trabajar** directamente con Jetpack Compose.
- **Crear** las ramas de desarrollo y organizar el trabajo siguiendo Git Flow.
- **Compartir** avances en Google Drive.
- **Configurar** emuladores API 22 cuanto antes.
- **Realizar** pair programming para las historias asignadas.
- **Correr** backend en local para desarrollo y pruebas.
- **Actualizar** documentos en el repositorio conforme avance el trabajo.

---

## Próximas Acciones

- Montar proyecto base en `develop` usando API 22 y Jetpack Compose.
- Completar la estrategia de pruebas en el documento compartido.
- Bajar y probar el backend de Node.js.
- Realizar avance técnico en Android Studio apoyándose en Copilot si es posible.
- Mantener comunicación constante para avanzar de forma sincronizada.

---

**Hora de Cierre:** 19:56  
