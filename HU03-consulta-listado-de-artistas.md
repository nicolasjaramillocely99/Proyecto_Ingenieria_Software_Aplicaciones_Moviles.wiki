### Descripción
**Como** usuario visitante  
**Quiero** ver el listado de artistas
**Para** escoger los que más me interesan

### Persona Asignada
Juan Camilo Hernández Saavedra

### Prioridad
Alta

---

## Criterios de Aceptación

1. La aplicación debe mostrar los artistas en formato de cuadrícula con 2 columnas.
2. Cada tarjeta de artista debe mostrar una foto y el nombre del artista.
3. La lista de artistas debe permitir desplazamiento vertical (scroll) para visualizar todos los artistas disponibles.
4. Debe existir un botón flotante "+" ubicado en la esquina superior derecha de la pantalla. Dicho botón se usará para crear artistas nuevos.
5. La pantalla debe mostrar una barra de navegación inferior con las opciones: Álbumes, Artistas, Coleccionistas y Mi Colección.
6. El título "Artistas" debe estar visible en la parte superior de la pantalla.
7. Al tocar un artista de la cuadrícula, la aplicación debe navegar a la pantalla de detalle del artista seleccionado.
8. La aplicación debe mostrar un indicador de carga mientras se obtienen los datos de los artistas.
9. Si no hay artistas disponibles, debe mostrarse un mensaje indicando que la lista está vacía.

---

## Tareas de Implementación

| Código | Descripción de la Tarea | Estimación |
|--------|------------------------|------------|
| T03-01 | Definir el modelo de datos `Artista` (Clase con propiedades: id, nombre, fecha de nacimiento, fotoUrl, nacionalidad y biografía) | 0h 30m |
| T03-02 | Crear el módulo para la funcionalidad de artistas| 0h 30m |
| T03-03 | Crear la tabla en el repositorio `ArtistRepository` con datos de prueba iniciales | 0h 30m |
| T03-04 | Diseñar el layout principal de la lista de artistas | 1h 00m |
| T03-05 | Integrar  placeholders y manejo de errores | 1h 00m |
| T03-06 | Configurar el componente de navegación definiendo acciones de navegación | 0h 30m |
| T03-07 | Implementar estados de carga (ProgressBar), estado vacío y manejo de errores en la UI | 0h 30m |
| T03-08 | Realizar pruebas unitarias para la lógica de carga de artistas | 1h 00m |
| T03-09 | Realizar pruebas de UI (scroll, clics, navegación) y verificar todos los criterios de aceptación | 1h 00m |
| T03-10 | Optimizar rendimiento | 1h 00m |
| T03-11 | Aplicar animaciones al hacer clic en artistas y transiciones entre pantallas | 0h 30m |

**Tiempo total estimado:** 08h

## Diseño de la interfaz 
<img width="571" height="1296" alt="image" src="https://github.com/user-attachments/assets/b4c33813-d2e1-4820-9353-9df1e5f98875" />
