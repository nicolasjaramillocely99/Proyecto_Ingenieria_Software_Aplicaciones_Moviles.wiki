Se realizó el perfilamiento de la aplicación mediante la herramienta profiler de Android Studio, con el fin de conocer el consumo de memoria, uso de CPU y manejo de Threads de la aplicación.

## Dispositivos utilizados:

* Android 16.0, API 36, Pixel 7
* Android 16.0, API 36, Pixel 9 Pro XL 
* Android 12.0, API 31, Pixel 2
## Pasos a seguir en el perfilamiento:

* Inicio en la pantalla de álbumes
* Se realiza Click en el botón de crear álbum
* Se retrocede a la pantalla de álbumes y se da click en el detalle del primer álbum
* Se entra a la pantalla de artistas
* Se da click en el detalle del primer artista
* Se da click en la pantalla de coleccionistas


# Pixel 7  simulación:

## CPU:
<img width="3731" height="407" alt="image" src="https://github.com/user-attachments/assets/37414ef0-001e-417d-ac76-32c42cabbdfd" />

## Threads:
<img width="3676" height="547" alt="image" src="https://github.com/user-attachments/assets/9e12d1bf-da43-4b4f-8ade-21e21a4e173e" />

## Memory:
<img width="3679" height="820" alt="image" src="https://github.com/user-attachments/assets/977304bf-512b-466c-8374-3002e92f4a71" />

# Pixel 2:
## CPU:
<img width="3654" height="343" alt="image" src="https://github.com/user-attachments/assets/6e301e71-00dd-4d23-ac62-19d8584e0e9d" />

## Threads:
<img width="3657" height="481" alt="image" src="https://github.com/user-attachments/assets/ded4422a-6d82-4f85-b4e3-0338ad2c564c" />

## Memory:
<img width="3673" height="856" alt="image" src="https://github.com/user-attachments/assets/a774173f-a60b-41f4-916a-3b9fc47106f2" />

# Pixel 9 pro XL:
## CPU:
<img width="3649" height="381" alt="image" src="https://github.com/user-attachments/assets/9e711eb2-b11b-4db2-b9e5-9f31941e7d9f" />

## Threads:
<img width="3653" height="539" alt="image" src="https://github.com/user-attachments/assets/f4ce1800-192e-4ae0-8f9e-dfa905900940" />

## Memory:
<img width="3653" height="813" alt="image" src="https://github.com/user-attachments/assets/8454eabf-2bcd-47da-a25b-52bd017a4203" />

# Conclusiones:
* No se encontraron bugs, errores o problemas en el aplicativo, esto gracias a que se siguieron buenas prácticas en el desarrollo de la aplicación.
* No se evidencia un uso excesivo ni de memoria ni de CPU en ninguno de los perfilamientos realizados.
* En los dispositivos físicos se encuentra un mayor uso de memoria, principalmente en el renderizado de los gráficos.
* También se encuentra un cambio de uso de memoria mínimo en cada transición entre pantallas, y una posterior recuperación de esta.
