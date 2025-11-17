Se realizó el perfilamiento de la aplicación mediante la herramienta profiler de Android Studio, con el fin de conocer el consumo de memoria, uso de CPU y manejo de Threads de la aplicación.

## Dispositivos utilizados:

* Android 16.0, API 36, Simulador pixel 7
* Android 16.0, API 36, Samsung Galaxy S25 Ultra
* Android 12.0, API 31, Samsung Galaxy S10 +
## Pasos a seguir en el perfilamiento:

* Inicio en la pantalla de álbumes
* Se realiza Click en el botón de crear álbum
* Se retrocede a la pantalla de álbumes y se da click en el detalle del primer álbum
* Se entra a la pantalla de artistas
* Se da click en el detalle del primer artista
* Se da click en la pantalla de coleccionistas


# Pixel 7 simulación:

## CPU:
<img width="1098" height="187" alt="image" src="https://github.com/user-attachments/assets/434a7191-1adb-4c8a-95fc-d2e42c6acccc" />

## Threads:
<img width="1094" height="161" alt="image" src="https://github.com/user-attachments/assets/818b3325-e0ba-4c91-aba0-fcdbd627364d" />

## Memory:
<img width="1113" height="339" alt="image" src="https://github.com/user-attachments/assets/160e2d04-5e08-47a4-a017-9911cfb719ab" />

# Samsung Galaxy S25 Ultra:
## CPU:
<img width="1098" height="166" alt="image" src="https://github.com/user-attachments/assets/316609ec-47b1-44ae-8388-4a3f8496a4f3" />

## Threads:
<img width="1101" height="145" alt="image" src="https://github.com/user-attachments/assets/8fe6f13a-83ec-4345-9916-beeef5256627" />

## Memory:
<img width="1090" height="320" alt="image" src="https://github.com/user-attachments/assets/889e8b9f-c8c4-4e90-b0f3-1b085b856471" />

# Samsung Galaxy S10 +:
## CPU:
<img width="1179" height="156" alt="image" src="https://github.com/user-attachments/assets/2ba349cb-66f7-4738-acc1-913b87a4030a" />

## Threads:
<img width="1175" height="181" alt="image" src="https://github.com/user-attachments/assets/89de1a3e-70a2-4e27-b399-b2da75819559" />

## Memory:
<img width="1171" height="342" alt="image" src="https://github.com/user-attachments/assets/731cf277-014c-44ee-8128-830d2b073c12" />

# Conclusiones:
* No se encontraron bugs, errores o problemas en el aplicativo, esto gracias a que se siguieron buenas prácticas en el desarrollo de la aplicación.
* No se evidencia un uso excesivo ni de memoria ni de CPU en ninguno de los perfilamientos realizados.
* En los dispositivos físicos se encuentra un mayor uso de memoria, principalmente en el renderizado de los gráficos.
* También se encuentra un cambio de uso de memoria mínimo en cada transición entre pantallas, y una posterior recuperación de esta.
