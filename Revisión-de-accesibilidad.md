# Revisión de accesibilidad
## Test de accesibilidad (AccessibilityScanner)

Mediante la aplicación "AccessibilityScanner" se realizó un análisis de accesibilidad en todas las pantallas de la aplicación con los siguientes resultados:

### Listado de álbumes

<img width="300" alt="screenshot_Vinilos_2025-11-29-16_07_20" src="https://github.com/user-attachments/assets/c8efde32-bfa5-44e1-a136-6aec35aa544e" />

* **Descripciones de elementos [45,124][356,226]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que no se puede hacer clic: "Álbumes" es idéntico al de otros 1 elementos.

* **Texto no expuesto [45,310][518,987]**
Hemos detectado varios textos que posiblemente no se estén mostrando, incluido "Rubén Blades y Seis del Solar".
Es posible que este elemento no muestre su contenido a los servicios de accesibilidad.

* **Texto no expuesto [563,310][1035,986]**
Posible texto detectado: blodes
Comprueba que la etiqueta de accesibilidad de este elemento incluya su texto de forma visible.

* **Texto no expuesto [563,310][1035,986]**
Posible texto detectado: a man and his muaic
Comprueba que la etiqueta de accesibilidad de este elemento incluya su texto de forma visible.

### Detalle de un álbum
No presentó alertas de accesibilidad

### Creación de un álbum
No presentó alertas de accesibilidad

### Listado de artistas

<img width="300" alt="screenshot_Vinilos_2025-11-29-16_08_56" src="https://github.com/user-attachments/assets/749f7939-0073-48df-a338-20bd301ab3a4" />

* **Descripciones de elementos [45,124][323,226]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que no se puede hacer clic: "Artistas" es idéntico al de otros 1 elementos.

### Detalle de un artista

<img width="300" alt="screenshot_Vinilos_2025-11-29-16_09_06" src="https://github.com/user-attachments/assets/45ace758-7ed8-4e83-94d7-79c843e6138a" />

* **Descripciones de elementos [0,1980][252,2205]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que se puede hacer clic: "Álbumes" es idéntico al de otros 1 elementos.

* **Descripciones de elementos [45,310][1035,1154]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que no se puede hacer clic: "Rubén Blades Bellido de Luna" es idéntico al de otros 1 elementos.

<img width="300" alt="screenshot_Vinilos_2025-11-29-16_09_16" src="https://github.com/user-attachments/assets/a98c0cc1-38c2-4ee7-9550-fc544dd4aad2" />

* **Descripciones de elementos [45,265][1035,584]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que no se puede hacer clic: "Rubén Blades Bellido de Luna" es idéntico al de otros 1 elementos.

* **Descripciones de elementos [133,1501][386,1754]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que no se puede hacer clic: "Buscando América" es idéntico al de otros 1 elementos.

* **Descripciones de elementos [214,1833][305,1890]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que no se puede hacer clic: "1984" es idéntico al de otros 1 elementos.

* **Descripciones de elementos [579,1501][832,1754]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que no se puede hacer clic: "Poeta del pueblo" es idéntico al de otros 1 elementos.

### Listado de coleccionistas

<img width="300" alt="screenshot_Vinilos_2025-11-29-16_09_30" src="https://github.com/user-attachments/assets/dca5fc40-08d8-43f1-ac3a-08d213eeaf25" />

* **Contraste del texto [90,734][473,791]**
¿Por qué no aumentas la relación de contraste entre el color de fondo y de primer plano del texto de este elemento?
La relación de contraste del texto del elemento es 2.34. Esta cifra se basa en una estimación del color #7C3AED del primer plano y del color #352852 del segundo plano. Te recomendamos que uses colores que aumenten la relación de contraste más de 4.50 para textos de pequeño tamaño o a 3.00 para textos de gran tamaño.

* **Contraste del texto [608,734][990,791]**
¿Por qué no aumentas la relación de contraste entre el color de fondo y de primer plano del texto de este elemento?
La relación de contraste del texto del elemento es 2.34. Esta cifra se basa en una estimación del color #7C3AED del primer plano y del color #352852 del segundo plano. Te recomendamos que uses colores que aumenten la relación de contraste más de 4.50 para textos de pequeño tamaño o a 3.00 para textos de gran tamaño.

* **Descripciones de elementos [45,119][563,221]**
Hay varios elementos con la misma descripción.
El texto hablado de este elemento en el que no se puede hacer clic: "Coleccionistas" es idéntico al de otros 1 elementos.

## Test de accesibilidad (TalkBack)
Se realizó una prueba de accesibilidad de forma manual, mediante la herramienta de accesibilidad "TalkBack", la cuál permite una navegación lineal y exploración táctil. A continuación se presentan los hallazgos:

* Los comentarios por voz de muchos de los elementos no describen de manera adecuada algunos elementos, ya que no posee una descripción completa. Se recomienda mejorar estas descripciones para que sean mas detalladas.
* Los flujos de trabajo se pueden completar satisfactoriamente y es posible llegar a todos los elementos deslizando el dedo.

## Analizador de código estático LINT
Se realizó una prueba mediante el analizador de código estático incorporado en Android Studio. Las incidencias de accesibilidad encontradas fueron las siguientes:

<img width="693" height="343" alt="image" src="https://github.com/user-attachments/assets/3ccfd149-5c75-4bdd-ad3f-a42c933cc35e" />

No se encontró la pestaña "Android Lint: Accessibility", por lo que no se presentaron incidencias de accesibilidad en código.

## Mejoras a realizar:
* El principal problema encontrado esta relacionado con la repetición de texto en las descripciones. Se recomienda mejorar el texto descriptivo para diferenciar campos que tengan el mismo texto para mostrar.
* Con la herramienta de exploración táctil se encontró que se puede mejorar la descripción de muchos elementos, para que represente de forma más completa cada elemento en pantalla.
* Se presentó una alerta por contraste de texto en una de las pantallas. Se recomienda cambiar el color de estos campos para que presenten un mayor contraste.

