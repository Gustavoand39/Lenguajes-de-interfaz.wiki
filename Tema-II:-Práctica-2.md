# Práctica No. 2 - Hola Mundo

### RESUMEN
En la presente práctica se revisa de manera más profundizada como imprimir un “Hola Mundo”, así como revisar línea a línea la ejecución del programa y analizando los registros que son usados para lograr la impresión de la cadena.

### OBJETIVO
Aprender de manera sencilla como se programa un simple “Hola Mundo” para comenzar a aprender cómo funcionan los registros y cómo hacer un uso correcto de ellos, así como todo lo que implica relacionado a ello.

### INTRODUCCIÓN
Se analizará de manera detallada cada línea de ejecución del programa para tratar de comprender los registros, así como puntualizar pequeños detalles que aclaren mejor como hacer uso de los registros y cómo poder realizar las operaciones necesarias para poder imprimir una cadena de texto en consola. En este caso, se imprimirá un mensaje de texto con el mensaje de “Hola Mundo”, necesario para sentar las bases básicas en todo lenguaje de programación.

### METODOLOGÍA

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220810226-f0e46e18-f1c6-45c1-a6ff-26e294396dc9.png" width="700">
</p>

**Section .data**

En esta sección estaremos indicando que aquí comenzaremos a definir la sección de datos, todo lo que escribamos después de esta línea, pertenecerá a esta sección. Básicamente es una sección que se usa para almacenar datos y variables.

En la siguiente línea estaremos declarando una cadena de caracteres y el nombre con el que haremos referencia a dicha cadena será el de ‘mensaje’. Con la palabra ‘**db**’ estaremos haciendo uso de una directiva usada para declarar datos de tipo cadena de caracteres. El numero 10 indica un salto de línea al final de la cadena y con el numero 0 indicamos el final de dicha cadena.

**Section .text**

En esta sección es donde se encontrará todo nuestro código principal de nuestro programa.

La línea ‘**global _start**’ estaremos indicando el punto inicial donde nuestro programa comenzará. La palabra ‘global’ permite que una etiqueta sea visible y accesible desde cualquier parte del código.

La línea ‘**mov eax, 4**’ indica que estamos haciendo una llamada al sistema para poder hacer uso de la función ‘write’. En cuanto al registro ‘**eax**’, normalmente se usa como acumulador para operaciones aritméticas y lógicas. Y para la palabra ‘mov’, es usada para poder mover los datos entre los registros y la memoria.

La línea ‘mov ebx, 1’ puede significar que el programa puede usar ese valor para realizar operaciones posteriores en el registro.

En la línea ‘mov ebx, mensaje’ estamos pasando la cadena de caracteres a la función write.

La línea siguiente ‘mov edx, 13’ estaremos indicando la longitud que tendrá dicha cadena.

Para realizar una interrupción haremos uso de la línea ‘int 0x80’. La palabra ‘int’ significa interrupción.

La línea ‘mov eax, 1’ especifica que estamos haciendo una llamada al sistema para hacer uso de la función ‘exit’.

‘xor ebx, ebx’ permite establecer un registro en cero de manera eficiente. Esto indica que el programa se ejecutó de manera eficiente y no surgieron problemas.

Finalmente realizamos otra interrupción, pero esta vez para terminar la ejecución del programa.

### RESULTADOS
Corresponde a los datos obtenidos experimentalmente y tratados estadísticamente. Lo ideal es que utilices tablas para organizar y resumir.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220818875-3ff8287f-0319-416c-b52a-38d041008526.png" width="700">
</p>
Obtenemos finalmente una impresión en consola de la cadena de caracteres “Hola Mundo”.

### ANÁLISIS
Los resultados fueron los esperados y el poder realizar esta práctica hará que los conocimientos obtenidos sean reforzados de mejor manera.

### CONCLUSIONES
Esta práctica permite reafirmar los conocimientos obtenidos en la práctica del Tema I y conocer mucho mejor qué es lo que hemos hecho para lograr dicho resultado. Estoy casi seguro que esto me permitió sentar las bases básicas para conocer el mundo del lenguaje ensamblador, haciendo posible entender el código muy fácil y sin complicaciones

### REFERENCIAS
* Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (n.d.). https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos
* Losada, A. (n.d.-b). Explotación de software en arquitecturas x86 (I): Introducción y explotación de buffer overflows. https://blog.softtek.com/es/explotaci%C3%B3n-de-software-en-arquitecturas-x86-i-introducci%C3%B3n-y-explotaci%C3%B3n-de-un-buffer-overflow