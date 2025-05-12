## Optimización del rendimiento y uso de recursos

Durante la implementación de las historias de usuario del Sprint 2, se incorporaron mejoras técnicas enfocadas en la eficiencia del consumo de red y el uso de memoria. Aunque se trató de una iteración centrada en funcionalidades nuevas, aplicamos desde el inicio prácticas que contribuyen a la estabilidad y desempeño de la aplicación.

Uno de los enfoques fue la **reducción de peticiones innecesarias** a los servicios REST. Para esto se implementaron mecanismos de cacheo en los `ViewModel`, permitiendo almacenar temporalmente los datos descargados y evitar múltiples solicitudes al mismo endpoint mientras la app permanece activa. Esta decisión fue especialmente útil en vistas como el listado de artistas y coleccionistas, donde la navegación entre pantallas podría generar recargas redundantes.

Además, se fortaleció el manejo eficiente de memoria al mantener los datos cargados en estructuras observables (`LiveData`/`StateFlow`), gestionadas por el `ViewModel`. 

El comportamiento de la aplicación fue perfilado en tres dispositivos con características distintas, utilizando Android Studio Profiler, y los resultados reflejaron una ejecución estable sin indicadores de uso excesivo de recursos. Esto permitió validar de forma práctica las decisiones tomadas respecto a la arquitectura y al consumo eficiente de memoria y red.
