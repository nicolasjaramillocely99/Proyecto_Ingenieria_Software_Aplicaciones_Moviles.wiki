### Descripción
**Como** usuario visitante  
**Quiero** consultar el listado de coleccionistas  
**Para** seleccionar el que más me interese

### Persona Asignada  
Julian David Rodriguez

### Prioridad  
Alta

---

## Criterios de Aceptación

1. La aplicación debe mostrar los coleccionistas en formato de cuadrícula con 2 columnas.  
2. Cada tarjeta debe mostrar avatar/foto, nombre del coleccionista y un dato resumido (p. ej., “Álbumes: N” o ciudad/país).  
3. La lista debe permitir desplazamiento vertical (scroll) para visualizar todos los coleccionistas disponibles.  
4. Debe existir un botón flotante “+” ubicado en la esquina superior derecha de la pantalla. Este botón se usará para crear un nuevo coleccionista.  
5. La pantalla debe mostrar una barra de navegación inferior con las opciones: Álbumes, Artistas, **Coleccionistas** y Mi Colección.  
6. El título “Coleccionistas” debe estar visible en la parte superior de la pantalla.  
7. Al tocar un coleccionista, la aplicación debe navegar a la pantalla de detalle del coleccionista seleccionado.  
8. Las imágenes/avatares deben cargarse de forma asíncrona sin bloquear la interfaz de usuario.  
9. La pantalla debe mostrar un indicador de carga mientras se obtienen los datos de los coleccionistas.  
10. Si no hay coleccionistas disponibles, debe mostrarse un mensaje indicando que la lista está vacía.  
11. (Opcional pero recomendado) Si ocurre un error al cargar, debe mostrarse un mensaje de error con opción a reintentar.

---

## Tareas de Implementación

| Código | Descripción de la Tarea | Estimación |
|--------|--------------------------|------------|
| T05-01 | Crear el módulo/feature de **coleccionistas** (estructura de paquetes) | 0h 20m |
| T05-02 | Definir el modelo de datos `Coleccionista` (id, nombre, avatarUrl, pais, ciudad, bioCorta, totalAlbumes) | 0h 30m |
| T05-03 | Crear `CollectorRepository` con datos hardcodeados para pruebas iniciales | 0h 30m |
| T05-04 | Diseñar el layout del **item** (tarjeta en grid) | 0h 45m |
| T05-05 | Diseñar el layout principal (Grid 2 columnas + AppBar + FAB + BottomNav) | 1h 00m |
| T05-06 | Integrar placeholders, manejo de errores e imágenes asíncronas | 0h 45m |
| T05-07 | Configurar el componente de navegación y acciones (lista → detalle, FAB → crear) | 0h 30m |
| T05-08 | Implementar estados de UI: carga (Progress), vacío y error con reintento | 0h 45m |
| T05-09 | Implementar navegación al detalle pasando el ID del coleccionista y probar transiciones | 0h 30m |
| T05-10 | Pruebas unitarias de la lógica de carga (repositorio/viewmodel) | 1h 00m |
| T05-11 | Pruebas de UI (scroll, clics, navegación, estados) y verificación de criterios | 1h 00m |
| T05-12 | Optimización de rendimiento (recycled items, diffing, caching básico) | 0h 45m |
| T05-13 | Aplicar animaciones al hacer clic y transiciones entre pantallas | 0h 30m |

**Tiempo total estimado:** 9h 50m

## Diseño de interfaz

<img width="667" height="1391" alt="image" src="https://github.com/user-attachments/assets/7ab58e1d-4e6e-4cb6-865c-9514b8b2269b" />
