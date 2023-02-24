# Práctica No. 1 - Medio sumador en Minecraft

### Resumen
Se ha realizado una compuerta lógica donde se han aplicado los conocimientos básicos de las compuertas lógicas llevado al videojuego de Minecraft, aclarando su funcionamiento y mostrando los resultados finales con su respectiva tabla de verdad.

### Objetivo
Conocer el funcionamiento de las compuertas lógicas básicas haciendo un Medio Sumador dentro del videojuego Minecraft.

### Introducción


### Metodología

**Compuerta AND**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221002845-82258f7b-dcb9-4f78-aae2-1efeed53047e.png" width="700">
</p>

**Compuerta NOT**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221004285-fbfbbd8c-0c10-4a4e-a5cc-32b39b11f9b3.png" width="700">
</p>

**Compuerta OR**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221004687-ead25346-a0e9-4a52-90a8-f575cf4aa522.png" width="700">
</p>

En este caso se ha realizado cada una de las compuertas lógicas que conformar el medio sumador. Este incluye:
* 2 compuertas NOT.
* 3 compuertas AND.
* 1 compuerta OR.

Con ayuda de dos palancas estaremos ingresando los 1's y 0's dentro de la compuerta, estas activarán el mecanismo dependiendo de los resultados. Por ejemplo, si en la palanca B la activamos, la compuerta NOT invertirá la señal convirtiendo el 1 en un 0 y viceversa, en la siguiente compuerta que es la AND, debe recibir ambas señales de entrada en 1 para que su salida también sea 1 y llegue a la compuerta OR.

De la señal de las dos palancas, se agregan dos 'caminos' que llevan a otra compuerta AND, de la seña de la palanca A que debe llegar a la otra compuerta AND, igualmente debe pasar por una compuerta OR.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221007454-39f0bc06-2481-4242-8eed-2f832c672d6f.png" width="700">
</p>

### Análisis

### Conclusiones

### Referencias

* Enlace al video de youtube donde se muestra el funcionamiento del Medio Sumador: [Medio sumador en Minecraft](https://youtu.be/Yz6LBeFIkPA)
* Compuerta lógica XOR. (201 C.E., May 5). MecatrónicaLATAM. Retrieved February 23, 2023, obtenido de https://www.mecatronicalatam.com/es/tutoriales/electronica/compuertas-logicas/compuerta-xor/
* X. (2022, March 17). Circuito de medio sumador y sumador completo | UNIGAL. 🎓 UNIGAL.MX 🎓.
https://unigal.mx/circuito-de-medio-sumador-y-sumador-completo/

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

# Práctica No. 3 - Suma en Ensamblador

### Resumen

### Objetivo

### Introducción

### Metodología

### Resultados

### Análisis

### Conclusiones

### Referencias

# Práctica No. 4 - Resta en Ensamblador

### Resumen

### Objetivo

### Introducción

### Metodología

### Resultados

### Análisis

### Conclusiones

### Referencias

# Práctica No. 5 - Multiplicación

### Resumen
En este trabajo se realiza la multiplicación entre dos números, obteniendo así su resultado en consola. Es un programa similar a las prácticas pasadas, solo que, en esta ocasión, cambiando la operación.

### Objetivo
Comprender como obtener el resultado entre dos números que son multiplicados, así como, saber un poco el funcionamiento de la palabra '**mul**' y sus características.

### Introducción


### Metodología

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220955640-1d658348-fc52-4870-b03c-4b692df4c23c.png" width="700">
</p>

El código realiza una serie de operaciones matemáticas y luego imprime el resultado en consola. A continuación, se explicará el código línea por línea:

* La primera línea define la sección de datos llamada '**.bss**' y se declara una variable llamada 'resultado' que se trata de un byte reservado (resb) para contener un solo valor.
* La siguiente línea define una sección de código llamada '**.text**' y declara que la función "**_start**" sea global, esto indica que es la función de inicio del programa.
* Dentro de las siguientes líneas de código se realiza la multiplicación de dos números. Primero, se mueve el número 3 al registro AX y luego se mueve el número 3 al registro CS. En seguida, se multiplica el contenido de AX y CX, lo que produce el resultado de 9, este será almacenado en los registros DX y AX.
* Se agrega el número 48 al contenido de 48, al agregar este número al resultado hará que el resultado de la multiplicación sea convertido a su representación en ASCII.
* Ahora se mueve el contenido de AX a la variable "resultado" definida en un inicio.
* Ahora llamaremos la función del sistema de escritura 'write' con las siguientes líneas:
    * **EAX = 4:** Código de llamada del sistema para la función 'write'.
    * **EBX = 1:** Descriptor de archivo para la salida estándar.
    * **ECX:** La dirección de la palabra resultado.
    * Finalmente realiza una interrupción para salir.
* Después de imprimir el resultado, se realiza una llamada del sistema para 'exit' y poder salir del programa.

### Resultados

### Análisis

### Conclusiones

### Referencias

# Práctica No. 6 - División en Ensamblador

### Resumen

### Objetivo

### Introducción

### Metodología

### Resultados

### Análisis

### Conclusiones

### Referencias