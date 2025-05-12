# Optimización del rendimiento y uso de recursos

## Uso de Cache en Room para reducir las peticiones HTTP

![image](https://github.com/user-attachments/assets/e3b43c84-0fd7-4ba7-8914-842c3b7138de)


Se implementó el Cache de los datos en una base de datos local con Room para evitar las llamadas HTTP ya que el Repositorio obtiene los datos primero del origen local (Aplicando el "Offline-First Approach") y si no están disponibles, se obtienen del origen remoto usando Retrofit.

Durante la implementación de las historias de usuario del Sprint 2, se incorporaron mejoras técnicas enfocadas en la eficiencia del consumo de red y el uso de memoria. Aunque se trató de una iteración centrada en funcionalidades nuevas, aplicamos desde el inicio prácticas que contribuyen a la estabilidad y desempeño de la aplicación.

Uno de los enfoques fue la **reducción de peticiones innecesarias** a los servicios REST. Para esto se implementaron mecanismos de cacheo en los `ViewModel`, permitiendo almacenar temporalmente los datos descargados y evitar múltiples solicitudes al mismo endpoint mientras la app permanece activa. Esta decisión fue especialmente útil en vistas como el listado de artistas y coleccionistas, donde la navegación entre pantallas podría generar recargas redundantes.

Además, se fortaleció el manejo eficiente de memoria al mantener los datos cargados en estructuras observables (`LiveData`/`StateFlow`), gestionadas por el `ViewModel`. 

El comportamiento de la aplicación fue perfilado en tres dispositivos con características distintas, utilizando Android Studio Profiler, y los resultados reflejaron una ejecución estable sin indicadores de uso excesivo de recursos. Esto permitió validar de forma práctica las decisiones tomadas respecto a la arquitectura y al consumo eficiente de memoria y red.



# Reporte de Perfilamiento de la Aplicación - Sprint 2

## Objetivo

Evaluar el comportamiento de la app *Vinilos* en tiempo de ejecución, con foco en el uso de red, eficiencia en peticiones, y consistencia en el consumo de recursos en dispositivos físicos.

### Uso de Memoria

Se revisa el uso de Memoria y se llega a un valor de 230MB aprox de Uso en total en las actividades de navegar por el listado de albumns y mostrar el detalle de algunos de ellos

![image](https://github.com/user-attachments/assets/93d8b15b-1909-4ccd-aa1f-73c3dceb9a18)

### Uso de CPU

![image](https://github.com/user-attachments/assets/964060ad-e95e-4cbe-97a9-a6c6f94c72c5)


## Perfilamiento de Red

Se utilizó la herramienta **Network Inspector** de Android Studio durante la navegación por la vista de álbumes. En la prueba, la app realizó múltiples peticiones al endpoint `/albums`.

![Inspector](https://github.com/user-attachments/assets/162ad96e-7bc3-48af-b017-f93c8b4f9381)



- Se observan **5 peticiones consecutivas al endpoint `/albums`**, cada una con respuesta `304 Not Modified`, lo que indica que el servidor respondió sin retransferir el cuerpo (caché en uso).
- Los tiempos de respuesta fueron muy bajos, entre 1 ms y 29 ms.
- Esto demuestra que la app utiliza correctamente el control de caché HTTP y evita descargas innecesarias cuando no hay cambios.

---


