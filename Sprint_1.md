# Diseño Arquitectónico

La aplicación móvil de Vinilos está desarrollada utilizando el patrón arquitectónico MVVM (Model-View-ViewModel), recomendado por Google para aplicaciones Android modernas. Este patrón permite una separación clara de responsabilidades entre la lógica de presentación, la lógica de negocio y el acceso a datos, facilitando el mantenimiento, las pruebas y la escalabilidad del sistema.

El sistema está organizado en cuatro capas principales:

- Capa de Presentación (UI)
Contiene los Fragments responsables de mostrar la interfaz al usuario y de observar los datos expuestos por los ViewModel. Está compuesta por un único Activity (MainActivity) que actúa como contenedor de navegación para múltiples Fragments, permitiendo una navegación modular y flexible. Esta capa no contiene lógica de negocio.

- Capa de ViewModel
Los ViewModel sirven como intermediarios entre la UI y la capa de datos. Mantienen el estado de la interfaz de usuario, exponen datos reactivos usando LiveData y delegan las operaciones al repositorio correspondiente. Cada ViewModel está asociado a una funcionalidad específica, como AlbumViewModel, ArtistaViewModel, o ColeccionistaViewModel.

- Capa de Repositorio
Los repositorios encapsulan el acceso a los datos, ya sea desde servicios de red o, en iteraciones futuras, desde almacenamiento local. Proveen una interfaz limpia para que los ViewModel puedan acceder a los datos sin conocer los detalles de la fuente. Implementan toda la lógica necesaria para llamar a los endpoints REST proporcionados por el backend web existente.

- Capa de Servicios (API)
Los servicios están definidos como interfaces que describen los endpoints REST públicos del backend web. Esta capa se comunica directamente con la API y retorna los modelos necesarios.

## Tecnologías utilizadas
Kotlin como lenguaje principal de desarrollo

AndroidX + Jetpack Architecture Components

MVVM como patrón arquitectónico base

Consumo de servicios REST

LiveData + ViewModel para datos reactivos

Fragment + Navigation Component para el flujo de navegación

Mínimo SDK: Android Lollipop (API 21).

## Historias de usuario cubiertas  
En tres iteraciones se implementarán las historias de usuario del 1 al 8, las cuales están completamente cubiertas por este diseño arquitectónico:
- Sprint 1: HU01 y HU02.
- Sprint 2: HU03, HU04 y HU05.
- Sprint 3: HU06, HU07 y HU08.

Listar, ver detalle y crear álbumes

Listar y ver detalle de artistas

Listar y ver detalle de coleccionistas

Agregar pistas (tracks) a álbumes

Cada historia tiene al menos un Fragment, ViewModel y acceso a datos mediante Repositorio y Servicio API.
## Justificación del diseño
El uso de MVVM combinado con Navigation Component permite:

Separación de responsabilidades y alta cohesión

Escalabilidad modular para futuras historias

Pruebas unitarias y automatizadas más efectivas

Un diseño claro que se adapta a las buenas prácticas de desarrollo Android moderno

## Diagrama de Clases
![diagrama_clases](https://github.com/user-attachments/assets/d4978177-3814-49ce-9424-6993e0386bac)
## Diagrama de paquetes
![paquetes](https://github.com/user-attachments/assets/b3b847b0-a924-4ef2-bb28-c7da581b5009)
## Diagrama de componentes
<p align="center">
  <img src="https://github.com/user-attachments/assets/9825d156-fe63-4f91-b596-af382d89ef20" alt="Diagrama de componentes" width="600"/>
</p>

Historia de Usuario | Componentes involucrados
--|--
Listar álbumes | FragmentListaAlbumes, AlbumViewModel, RepositorioAlbum, ServicioAlbum
Ver detalle de álbum | FragmentDetalleAlbum, AlbumViewModel, RepositorioAlbum, ServicioAlbum
Crear álbum | FragmentCrearAlbum, AlbumViewModel, RepositorioAlbum, ServicioAlbum
Listar artistas | FragmentListaArtistas, ArtistaViewModel, RepositorioArtista, ServicioArtista
Ver detalle de artista | FragmentDetalleArtista, ArtistaViewModel, RepositorioArtista, ServicioArtista
Listar coleccionistas | FragmentListaColeccionistas, ColeccionistaViewModel, RepositorioColeccionista, ServicioColeccionista
Ver detalle de coleccionista | FragmentDetalleColeccionista, ColeccionistaViewModel, RepositorioColeccionista, ServicioColeccionista
Agregar pistas a álbum | FragmentAgregarPista, AlbumViewModel, RepositorioAlbum, ServicioAlbum



