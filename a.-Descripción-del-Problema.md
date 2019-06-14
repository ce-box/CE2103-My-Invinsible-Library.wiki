<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1559695781/CE2103/MILIB_logo_jd6toi.png"/>

# My Invinsible Library [MILIB]
<p align="justify">
<b>MILIB</b> corresponde al Proyecto III para el curso de Algoritmos y Estructuras de Datos II (CE2103), el mismo consiste en la implementación de una aplicación para almacenamiento de galerías de imágenes en bases de datos no relacionales con redundancia. El presente es un sistema cliente/servidor que permite el almacenamiento de galerías de imágenes con posibilidad de reponerse a fallos. El sistema desarrollado cuenta con:
ServerLibrary: Permite a múltiples clientes acceder a la información de MyInvincibleLibrary. Queda a criterio de cada grupo la implementación de este servidor. Pueden considerar hacerlo mediante sockets, REST API o algún otro que considere oportuno.</p>

* **RAID Library:** <p align="justify"> Permite el almacenamiento de las galerías y brinda redundancia al sistema. Esta biblioteca permite implementar las funciones Read, Write y Seek. El controlador se encarga de gestionar los discos virtuales. Cada disco virtual es una única carpeta en el sistema de archivos donde se encuentran los bloques de cada archivo.El controlador debe mantener cualquier información adicional para poder encontrar cada uno de los bloques del archivo y para poder recuperar datos en caso de perder alguno de los discos virtuales.</p>

* **Metadata DB:** <p align="justify"> Base de datos NoSQL para el almacenamiento de la metadata de las imágenes. _La información debe almacenarse en archivos JSON o XML._ Se debe gestionar la información de cada archivo, como mínimo debe tener los siguientes puntos: Nombre de la imagen, Autor, Año de creación, Tamaño y Descripción. SE debe mplementar el algoritmo de compresión Huffman Code para el almacenamiento de la metadata de las imágenes.</p>

* **MyIDE:** <p align="justify"> Permite a los múltiples clientes gestionar la metadata de las galerías de imágenes. Consiste en una aplicación que se instala en el cliente y sirve para acceder al servicio de MyInvincibleLibrary. Debe ser implementado en C++ y permite: Agregar Metadata, Consultar Metadata, Eliminar Metadata y Modificar Metadata. Además, se debe agregar una opción para abrir la imagen asociada a la metadata que se despliegue después de ejecutar la consulta. Adicionalmente el IDE debe proveer la posibilidad de agregar galerías o imágenes. Esta funcionalidad no debe ser implementada mediante scripts.</p>

# Pruebas del Sistema
<p align="justify"> Se espera que el sistema permita realizar todas las operaciones (Agregar Metadata, Consultar Metadata, Eliminar Metadata y Modificar Metadata, y agregar y abrir galerias o imágenes) desde MyIDE y que en caso de realizar consultas se puedan abrir las imágenes asociadas a los resultados mostrados, aún cuando se pierda alguno de los discos virtuales que almacenan la imagen.</p>

***
<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1559695781/CE2103/MILIB_logo_jd6toi.png" height = 100/>