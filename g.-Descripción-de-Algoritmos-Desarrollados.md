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
<p align="justify">
El algoritmo de Raid consta de  4 partes (insertar informacion, devolver informacion , eliminar informacion y recuperar informacion)explicaremos cada una de ellas a continuacion :
<h4>Insertar </h4>

<ul>
  <li>Se recibe una imagen  en formato String base64 la cual se transforma en una imagen fisica   y se recorte de manera fisica en varias 3 partes </li>

 <li>Una vez teniendo  la imagen principal en 3 partes  se traslada a un byte[] array cada image </li>
<li><p align = "justify">

``` Java
        BufferedImage primeraParte = image.getSubimage(0, 0, (image.getWidth()/3),image.getHeight());
        BufferedImage segundaParte = image.getSubimage(image.getWidth()/3, 0, image.getWidth()/3, image.getHeight());
        BufferedImage terceraParte = image.getSubimage(image.getWidth()/3*2, 0, image.getWidth()/3, image.getHeight());

        //Create a file to stream the out buffered image to
        File croppedFile1 = new File("/home/reds/Descargas/primeraParte.png");
        File croppedFile2 = new File("/home/reds/Descargas/segundaParte.png");
        File croppedFile3 = new File("/home/reds/Descargas/terceraParte.png");
```
</li>
  <li>Seguidamente metemos  los array en una funcion que lo que hace es que todos los array queden del mismo tamaño</li>
<li><p align = "justify">

``` Java
    public  static byte[][] cualEsmasGrande(byte[]array1,byte[]array2,byte[]array3){
        byte[][]arraysOrdenados=new byte[3][];
        int size1=array1.length;
        int size2=array2.length;
        int size3=array3.length;

        if(size1>=size2&&size1>=size3){
            arraysOrdenados[0]=array1;
            if(size2>size3){
                arraysOrdenados[1]=array2;
                arraysOrdenados[2]=array3;
            }
            else{
                arraysOrdenados[2]=array2;
                arraysOrdenados[1]=array3;
            }
        }
        if(size2>=size1&&size2>=size3){
            arraysOrdenados[0]=array2;
            if(size1>size3){
                arraysOrdenados[1]=array1;
                arraysOrdenados[2]=array3;
            }
            else{
                arraysOrdenados[2]=array1;
                arraysOrdenados[1]=array3;
            }
        }
        if(size3>=size1&&size3>=size2){
            arraysOrdenados[0]=array3;
            if(size1>size2){
                arraysOrdenados[1]=array1;
                arraysOrdenados[2]=array2;
            }
            else{
                arraysOrdenados[2]=array1;
                arraysOrdenados[1]=array2;
            }
        }
        return arraysOrdenados;
    }
```
</li>

 <li>Una vez los array del mismo tamaño  se calcula la paridad mediante una funcion que crea una byte[] array y cada elemento del array  es el resultado de aplicar una XOR a los  elementos de los arrays de la imagenes, entonces el elemento 1 del array de paridad es el resultado de aplicar la xor mediante el elemento 1  de los bytes array de las partes de las imagenes </li>
<li><p align = "justify">

``` Java
       public static byte [] XOR(byte array1[],byte array2[]){
        byte[] array2Lleno=rellenar(array1,array2);
        byte[] array_3 = new byte[array1.length];
        for(int i = 0; i < array1.length; i++)
        {
            array_3[i]= (byte) (array1[i] ^ array2Lleno[i]);
        }
        return array_3;
    }
```
</li>


 <li>Una vez calculado  el byte array de  paridad  se convierte a  un string en base64 y  se crea un archivo que crea  un txt  que contenga este string </li>

 <li>Con los tres archivos de  imagen dividida  y el archivo de texto que contiene el string de paridad se guarda de manera distribuida en los discos</li>

 <li>  La funcion que inserta los archivos de manera  distribuida   queda lista para que la proxima vez que se inserte otra imagen sea dstribiuida de manera diferente en loss discos asi la paridad no quede todo en un mismo disco</li>


</ul>

<h4>Devolver informacion </h4>

<ul>
<li>Se recibe una id  en formato String el cual es le nombre de la imagen a recuperar </li>

 <li>Se busca todos las subimagenes que contengan el id</li> 

<li>Seguidamente  tomamos todos las imagenes y las pegamos con la siguiente funcion</li>
<li><p align = "justify">

``` Java
 
        BufferedImage image1 = ImageIO.read(new File(croppedFile1.getAbsolutePath()));
        BufferedImage image2 = ImageIO.read(new File(croppedFile2.getAbsolutePath()));
        BufferedImage image3 = ImageIO.read(new File(croppedFile3.getAbsolutePath()));
        BufferedImage joined = new BufferedImage(image1.getWidth()*3,image.getHeight(), image1.getType());


        Graphics2D graph = joined.createGraphics();
        graph.drawImage(image1, 0, 0,null);
        graph.drawImage(image2, joined.getWidth()/3, 0,null);
        graph.drawImage(image3, joined.getWidth()/3*2, 0,null);

        File joinedFile = new File("/home/reds/Documentos/Tux.png");
        ImageIO.write(joined, "png", joinedFile);
```
</li>

 <li>Una vez  teniendo ese archivo los transformamos en un array de bytes  y este array lo pasamos a un String base 64</li>

 <li>Como ultimo  devolvemos este String Base 64 </li>

</ul>
<h4>Recuperacion  </h4>
<ul>
<li>Para recuperacion utlizamos el mismo concepto de calcular paridad
</li>
</ul>
</p>
***
<p align="center">
<img src="https://res.cloudinary.com/estalvgs1999/image/upload/v1559695781/CE2103/MILIB_logo_jd6toi.png" height = 100/>