## Estructuras de Datos Desarrolladas
***
### Lista Enlazada:
Tanto para Java como para C++ se realiza una implementación de una **lista genérica** , compuesta por nodos que pueden almacenar cualquier tipo de dato. En la solución se utilizan para almacenar gladiadores y las rutas encontradas por los algoritmos A* y Backtracking.
<p align="center">
<img src="https://media.geeksforgeeks.org/wp-content/cdn-uploads/gq/2015/03/Linkedlist_find_length.png" width="600" heigth="200"/>
</p>

### Nodo(Tree):
Se implementó la estructura Node que contiene un carácter, un int con la frecuencia de aparición y dos nodos hijos. Este se utiliza para la implementación del algoritmo huffman.

### Heap Tree:
Para implementar la **compresión** de la Metadata mediante el algoritmo de huffman, fue necesario implementar un árbol binario con los nodos explicados anteriormente. Este no se comporta como los árboles binarios en los que los hijos izquierdos son menores que los derechos, sino que busca comportarse como un árbol Heap (aunque, aclaramos que este no se implementó como tal) en el que el nodo padre es el que posee mayor peso. Para ver más de la implementación del árbol [click aquí](https://github.com/estalvgs1999/CE2103-My-Invinsible-Library/wiki/g.-Descripci%C3%B3n-de-Algoritmos-Desarrollados)!

<p align="center">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/38/Max-Heap.svg/1200px-Max-Heap.svg.png" height=320 width=430>
</p>

***
<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1559695781/CE2103/MILIB_logo_jd6toi.png" height = 100/>