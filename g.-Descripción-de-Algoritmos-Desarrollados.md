# Algoritmos Desarrollados
***
### Algoritmo de Compresión Huffman
<p align="justify">
La compresión Huffman es un algoritmo para disminuir el tamaño de la data y este forma parte de la idea detrás de la compresión de archivos. En este proyecto se implementó el algoritmo Huffman para comprimir la metadata de las imágenes. A continuación un <i>paper</i> con la explicación del algoritmo implementado.</p>

> **Nota:** Se comprime la Metadata cuando se guarda el archivo en el archivo "XML" base.

<ul>
<li><p align = "justify"><b>Conteo de caracteres: </b> Para el conteo de caracteres del texto a comprimir se crea un hash donde el key es el carácter y almacena (value) la frecuencia con la que aparece. Si el carácter se repite se le suma 1 a la frecuencia. Luego, se ordenan los caracteres de menor a meyor frecuencia. 
</p>

``` Java
   Map<Character, Integer> freq = new HashMap<>();
   for (int i = 0 ; i < text.length(); i++) {
      if (!freq.containsKey(text.charAt(i))) {
	freq.put(text.charAt(i), 0);
      }
      freq.put(text.charAt(i), freq.get(text.charAt(i)) + 1);
   }
```
</li>
<li><p align = "justify"><b>Crear el árbol: </b> Primero se crea un nodo hoja para cada carácter y se añaden a una lista ordenada de menor a mayor frecuencia. 
Luego se entra a un while que trabajará siempre y cuando la lista tenga un tamaño mayor a uno,  donde se toman los dos nodos con menor frecuencia (rigth y left), luego se crea un nuevo nodo que tiene por hijos los nodos tomados y la frecuencia será la suma de la frecuencia de los hijos. Por último, se ordena la lista y se repite el ciclo nuevamente.  
</p>
<p align = "center">
<img src="https://i0.wp.com/www.techiedelight.com/wp-content/uploads/2016/11/Huffman-Coding-1.png?resize=395%2C85&ssl=1"></p>

<p align = "center"><b>a. Nodos ordenados de menor a mayor frecuencia</b></p>
<p align = "center">
<img src="https://i1.wp.com/www.techiedelight.com/wp-content/uploads/2016/11/Huffman-Coding-2.png?resize=415%2C192&ssl=1"></p>
<p align = "center"><br><b>b. Se crean nodos a partir de los nodos menores</b></p>
<p align = "center">
<img src="https://i1.wp.com/www.techiedelight.com/wp-content/uploads/2016/11/Huffman-Coding-5.png?resize=330%2C317&ssl=1"></p>
<p align = "center"><b>c. Al final queda formado un árbol donde el nodo padre es el de mayor frecuencia</b></p></li>

<li><p align = "justify"><b>Creación de la tabla: </b> Primero, se pasa el nodo padre a la función recursiva <code>encode(Node node,Str code,Map<char,code> huffTable)</code> que recorre el árbol para generar el código asociado a cada carácter. Donde para los nodos derechos se colocan 1's y para los izquierdos 0's. Cuando llegan a un nodo hoja, se agregan el caracter y el código al map.</p></li>

<li><p align = "justify"><b>Codificación del texto: </b> Teniendo lista la tabla, se itera el texto a comprimir y se sustituye cada caracter por el código asociado en la tabla. Al final se guarda el texto comprimido en un archivo .txt junto con la tabla de equivalencias, que va al inicio del documento</p></li>

<li><p align = "justify"><b>Decodificación del texto: </b> Para decodificar el archivo, se toma el archivo y se almacena la tabla en un diccionario, luego se recorre el texto comprimido buscando los códigos y sustituyéndolos por el caracter que representan</p></li>
</ul>
 

***
### Algoritmo RAID

***
<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1559695781/CE2103/MILIB_logo_jd6toi.png" height = 100/>