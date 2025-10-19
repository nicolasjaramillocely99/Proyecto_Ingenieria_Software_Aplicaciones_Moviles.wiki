### Descripción
**Como** coleccionista  
**Quiero** asociar tracks a un álbum existente  
**Para** completar la información del álbum con su listado de canciones

### Persona Asignada
Juan Pablo Hidalgo Garcia

### Prioridad
Alta

---

## Criterios de Aceptación

1. La pantalla debe mostrar el título del álbum en la parte superior junto con su portada.
2. Debe existir un botón **“+ Agregar Track”** que abra un formulario para añadir una nueva canción.
3. El formulario de track debe incluir los siguientes campos:
   - Nombre del track *(obligatorio)*  
   - Duración *(opcional)*  
   - Número de pista *(opcional)*  
   - Compositor o artista colaborador *(opcional)*
4. Al guardar el track, este debe agregarse inmediatamente al listado de canciones del álbum.
5. Debe mostrarse la lista de tracks del álbum con el número de pista, nombre y duración.
6. Al seleccionar un track, debe abrirse una vista o modal con más detalles (nombre completo, artistas, duración, etc.).
7. El sistema debe validar que los campos obligatorios estén completos antes de permitir guardar.
8. Si ocurre un error al guardar o cargar los tracks, debe mostrarse un mensaje de error adecuado.
9. El botón **Guardar** debe mostrar un indicador de carga mientras se procesa la creación del track.
10. El usuario debe poder cancelar la operación de agregar track y volver al listado sin perder los datos ya cargados.
11. La vista debe incluir la barra de navegación inferior visible.
12. La pantalla debe permitir scroll vertical si la lista de tracks excede la altura visible.
13. Al completar exitosamente la adición de un track, se debe mostrar un mensaje de confirmación.

---

## Tareas de Implementación

| Código | Descripción de la Tarea | Estimación |
|--------|------------------------|------------|
| T08-01 | Crear modelo `Track` con propiedades requeridas (nombre, duración, número, compositor, id_álbum) | 0h 45m |
| T08-02 | Crear la clase de relación `AlbumTrack` o establecer relación directa en el modelo | 0h 30m |
| T08-03 | Diseñar la vista de listado de tracks con título, número y duración | 0h 45m |
| T08-04 | Implementar la vista y formulario para agregar un nuevo track | 1h 00m |
| T08-05 | Crear función para guardar un track asociado al álbum seleccionado | 1h 00m |
| T08-06 | Implementar validación de campos y control del estado del botón **Guardar** | 0h 30m |
| T08-07 | Implementar manejo de estados de carga y errores durante la creación y listado | 0h 45m |
| T08-08 | Actualizar la vista del álbum para reflejar la lista actualizada de tracks | 0h 45m |
| T08-09 | Configurar navegación entre detalle de álbum ↔ formulario de agregar track | 0h 30m |
| T08-10 | Aplicar animaciones o transiciones al abrir/cerrar el formulario de track | 0h 30m |
| T08-11 | Realizar pruebas unitarias de creación, validación y asociación de tracks | 1h 00m |
| T08-12 | Realizar pruebas de UI (agregar track, scroll, navegación, mensajes) | 1h 00m |

**Tiempo total estimado:** 9h 30m

## Diseño

<img width="517" height="1183" alt="image" src="https://github.com/user-attachments/assets/4305ddbb-5f2f-4858-ba75-4a7d3be2d2b2" />
