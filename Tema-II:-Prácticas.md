# Práctica No. 1 - Medio sumador en Minecraft

### Resumen
Se ha realizado una compuerta lógica donde se han aplicado los conocimientos básicos de las compuertas lógicas llevado al videojuego de Minecraft, aclarando su funcionamiento y mostrando los resultados finales con su respectiva tabla de verdad.

### Objetivo
Conocer el funcionamiento de las compuertas lógicas básicas haciendo un Medio Sumador dentro del videojuego Minecraft.

### Introducción
Se explicará el funcionamiento del Medio Sumador con un ejemplo realizado dentro de un videojuego, aplicando los conocimientos básicos de las compuertas lógicas, ya que este hacer uso de las compuertas AND, NOT y OR, por lo que se deberán implementar y para comprobar el funcionamiento del Sumador se comprobarán los resultados con su tabla de verdad.

### Metodología
<br>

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

En este caso, se ha realizado cada una de las compuertas lógicas que conformar el medio sumador. Este incluye:
* 2 compuertas NOT.
* 3 compuertas AND.
* 1 compuerta OR.

Con ayuda de dos palancas estaremos ingresando los 1's y 0's dentro de la compuerta, estas activarán el mecanismo y mostrarán los resultados de 'sum' y 'carry'. Por ejemplo, si en la palanca B la activamos, la compuerta NOT invertirá la señal convirtiendo el 1 en un 0 y viceversa. La siguiente compuerta que es la AND, debe recibir ambas señales de entrada en 1 para que su salida también sea 1 y llegue a la compuerta OR. En cuanto a la compuerta OR, su salida será de 1 cuando al menos una de sus entradas sea 1.

Conociendo lo anterior, un medio sumador es un circuito lógico digital que realiza la suma binaria de dos bits (1's y 0's). Este circuito consta de dos entradas (A y B) y dos salidas (S y C). La salida S corresponde al resultado de la suma de los dos bits de entrada, mientras que la salida C representa el acarreo generado por la suma de los dos bits de entrada.

El funcionamiento del medio sumador es sencillo. Cuando ambos bits de entrada son 0, tanto S como C serán 0. Si ambos bits son 1, S será 0 y C será 1. Si uno de los bits es 0 y el otro es 1, S será 1 y C será 0.

De esta manera, así es como funciona el Medio Sumador explicado de manera muy sencilla. En las referencias de esta práctica se puede encontrar el link de YouTube donde se muestra el funcionamiento del Sumador.

### Resultados
<br>

El resultado de la práctica fue satisfactorio, pudiendo completar el mecanismo con cada una de las compuertas que conforma la compuerta del Medio Sumador. Se puede observar cada compuerta que lo conforma en la siguiente imagen, así como el mecanismo en general:

**Vista aérea del mecanismo**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221007454-39f0bc06-2481-4242-8eed-2f832c672d6f.png" width="1000">
</p>

### Análisis
La práctica se realizó con éxito, comparando los resultados al ejecutar el mecanismo dentro del videojuego se puede confirmar que la tabla de verdad del Medio Sumador y los vistos del mecanismo, podemos corroborar que funciona a la perfección. Por lo tanto, el uso de las compuertas lógicas en esta prácticas son correctas.

### Conclusiones
Hacer es tipo de prácticas relacionadas con el mundo de los videojuegos siempre es algo grandioso desde mi punto de vista, ya que de esta manera podemos juntar el aprendizaje con algo que disfrutamos, como lo es el jugar videojuegos. Realizar esta práctica hizo reafirmar mis conocimientos en el funcionamiento de las compuertas lógicas y no fue una práctica para nada difícil de realizar, para mí fue divertida.

### Referencias
* Enlace al video de YouTube donde se muestra el funcionamiento del Medio Sumador: [Medio sumador en Minecraft](https://youtu.be/Yz6LBeFIkPA)
* Compuerta lógica XOR. (201 C.E., May 5). MecatrónicaLATAM. Retrieved February 23, 2023, obtenido de https://www.mecatronicalatam.com/es/tutoriales/electronica/compuertas-logicas/compuerta-xor/
* X. (2022, March 17). Circuito de medio sumador y sumador completo | UNIGAL. 🎓 UNIGAL.MX 🎓. 
https://unigal.mx/circuito-de-medio-sumador-y-sumador-completo/

<br>

# Práctica No. 2 - Hola Mundo

### RESUMEN
En la presente práctica se revisa de manera más profundizada como imprimir un “Hola Mundo”, así como revisar línea a línea la ejecución del programa y analizando los registros que son usados para lograr la impresión de la cadena. Durante esta práctica, se usan instrucciones básicas de ensamblador, uso de interrupciones, definición de secciones y cómo finalizar la ejecución del programa.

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
* En esta sección estaremos indicando que aquí comenzaremos a definir la sección de datos, todo lo que escribamos después de esta línea, pertenecerá a esta sección. Básicamente es una sección que se usa para almacenar datos y variables.

* En la siguiente línea estaremos declarando una cadena de caracteres y el nombre con el que haremos referencia a dicha cadena será el de ‘mensaje’. Con la palabra ‘**db**’ estaremos haciendo uso de una directiva usada para declarar datos de tipo cadena de caracteres. El numero 10 indica un salto de línea al final de la cadena y con el numero 0 indicamos el final de dicha cadena.

**Section .text**

* En esta sección es donde se encontrará todo nuestro código principal de nuestro programa.

* La línea ‘**global _start**’ estaremos indicando el punto inicial donde nuestro programa comenzará. La palabra ‘global’ permite que una etiqueta sea visible y accesible desde cualquier parte del código.

* La línea ‘**mov eax, 4**’ indica que estamos haciendo una llamada al sistema para poder hacer uso de la función ‘write’. En cuanto al registro ‘**eax**’, normalmente se usa como acumulador para operaciones aritméticas y lógicas. Y para la palabra ‘mov’, es usada para poder mover los datos entre los registros y la memoria.

* La línea ‘mov ebx, 1’ puede significar que el programa puede usar ese valor para realizar operaciones posteriores en el registro.

* En la línea ‘mov ebx, mensaje’ estamos pasando la cadena de caracteres a la función write.

* La línea siguiente ‘mov edx, 13’ estaremos indicando la longitud que tendrá dicha cadena.

* Para realizar una interrupción haremos uso de la línea ‘int 0x80’. La palabra ‘int’ significa interrupción.

* La línea ‘mov eax, 1’ especifica que estamos haciendo una llamada al sistema para hacer uso de la función ‘exit’.

* ‘xor ebx, ebx’ permite establecer un registro en cero de manera eficiente. Esto indica que el programa se ejecutó de manera eficiente y no surgieron problemas.

* Finalmente realizamos otra interrupción, pero esta vez para terminar la ejecución del programa.

### RESULTADOS

Obtenemos finalmente una impresión en consola de la cadena de caracteres “Hola Mundo”.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220818875-3ff8287f-0319-416c-b52a-38d041008526.png" width="1000">
</p>

### ANÁLISIS
Los resultados fueron los esperados y el poder realizar esta práctica hará que los conocimientos obtenidos sean reforzados de mejor manera.

### CONCLUSIONES
Esta práctica permite reafirmar los conocimientos obtenidos en la práctica del Tema I y conocer mucho mejor qué es lo que hemos hecho para lograr dicho resultado. Esta práctica permite conocer de mejor manera el funcionamiento del lenguaje ensamblador y como estaremos trabajando con él, aunque esto solo fue una vista muy básica pero no, por tanto, menos útil.

### REFERENCIAS
* Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (n.d.). https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos
* Losada, A. (n.d.-b). Explotación de software en arquitecturas x86 (I): Introducción y explotación de buffer overflows. https://blog.softtek.com/es/explotaci%C3%B3n-de-software-en-arquitecturas-x86-i-introducci%C3%B3n-y-explotaci%C3%B3n-de-un-buffer-overflow

<br>

# Práctica No. 3 - Suma en Ensamblador

### Resumen
Se realiza la suma de dos números en lenguaje ensamblador haciendo uso de la instrucción '**add**' que nos ayudará...

### Objetivo
Obtener el resultado entre la suma de dos números con números enteros y mostrar el resultado en consola. Además, conocer el uso de la instrucción '**add**'.

### Introducción

### Metodología

### Resultados

### Análisis

### Conclusiones

### Referencias
* Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (n.d.). https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos
* Mendoza-Soto, J. L. (2020a, October 30). Instrucciones INC, DEC, ADD y SUB para lenguaje ensamblador en EMU 8086 [Video]. YouTube. https://www.youtube.com/watch?v=hyfbD_PhVc8&feature=youtu.be

<br>

# Práctica No. 4 - Resta en Ensamblador

### Resumen

### Objetivo

### Introducción

### Metodología

### Resultados

### Análisis

### Conclusiones

### Referencias

<br>

# Práctica No. 5 - Multiplicación

### Resumen
En este trabajo se realiza la multiplicación entre dos números, obteniendo así su resultado en consola. Es un programa similar a las prácticas pasadas, solo que, en esta ocasión, cambiando la operación.

### Objetivo
Comprender como obtener el resultado entre dos números que son multiplicados, así como, saber un poco el funcionamiento de la palabra '**mul**' y sus características.

### Introducción
Al igual que en prácticas anteriores en este tema, se realizará un programa donde se multipliquen dos números, se obtenga el resultado de dicha multiplicación y se muestre en consola.

### Metodología

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220955640-1d658348-fc52-4870-b03c-4b692df4c23c.png" width="700">
</p>

**Uso de la palabra 'mul'**

La palabra mul en ensamblador es una instrucción que se utiliza para realizar la multiplicación de dos números enteros sin signo.
La sintaxis de la instrucción varía según la arquitectura de la CPU, pero en general toma uno o más operandos y multiplica su contenido, almacenando el resultado en un registro específico.

**Explicación**

El código realiza una serie de operaciones matemáticas y luego imprime el resultado en consola. A continuación, se explicará el código línea por línea:

* La primera línea define la sección de datos llamada '**.bss**' y se declara una variable llamada 'resultado' que se trata de un byte reservado (resb) para contener un solo valor.
* La siguiente línea define una sección de código llamada '**.text**' y declara que la función "**_start**" sea global, esto indica que es la función de inicio del programa.
* Dentro de las siguientes líneas de código se realiza la multiplicación de dos números. Primero, se mueve el número 3 al registro AX y luego se mueve el número 3 al registro CS. En seguida, se multiplica el contenido de AX y CX, lo que produce el resultado de 9, este será almacenado en los registros DX y AX.
* Se agrega el número 48 al contenido de 48, al agregar este número al resultado hará que el resultado de la multiplicación sea convertido a su representación en ASCII.
* Ahora se mueve el contenido de AX a la variable "resultado" definida en un inicio.
* Ahora llamaremos la función del sistema de escritura 'write' con las siguientes líneas:
    * **EAX = 4:** Código de llamada del sistema para la función 'write'.
    * **EBX = 1:** Descriptor de archivo para la salida estándar.
    * **ECX** La dirección de la palabra resultado.
    * Finalmente realiza una interrupción para salir.
* Después de imprimir el resultado, se realiza una llamada del sistema para 'exit' y poder salir del programa.

### Resultados

Se obtiene el resultado de imprimir dos números 3 entre sí, dicho resultado es de 9 y es el mostrado en la captura siguiente:
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221066659-36b53e5e-29b7-4781-ac7e-84a390f5e940.png" width="1000">
</p>

📝 **Nota:** En la imagen se muestra un '%' que se imprimía cada que ejecutaba el programa, sin importar lo que hiciera siempre se mostraba, pero no influía al resultado final de la práctica.

### Análisis
Realizar esta práctica fue sencilla ya que no requería de demasiada lógica de programación y los resultados fueron los esperados sin ningún contratiempo.

### Conclusiones
Este tipo de prácticas parecen sencillas, pero al tratarse de lenguaje ensamblador nos podemos dar cuenta que hasta la línea más simple de programar en otros lenguajes se puede tornar complicada. Pero siempre se pueden superar los contratiempos que surjan.

### Referencias
* Operadores Aritméticos. (n.d.). http://sistel.xp3.biz/microprocesadores/clases_ejemplos/masm/masm_op_aritmeticos.html

<br>

# Práctica No. 6 - División en Ensamblador

### Resumen
La práctica consiste en dividir dos números y mostrar su resultado en consola. Similar a las prácticas vistas anteriormente.

### Objetivo
Conocer el uso de la palabra div y aprender a realizar divisiones en ensamblador.

### Introducción
Esta práctica trata de obtener el resultado de dividir dos números enteros y obtener un resultado para imprimir en consola. Haciendo uso de la palabra **div** para realizar dicha operación.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221072903-710d3621-bd2b-4f77-aed9-ff5ed6eba904.png" width="700">
</p>

**Uso de la palabra 'div'**
La palabra "div" es una instrucción de lenguaje ensamblador que se utiliza para realizar operaciones de división en una computadora. Además, cabe destacar que la operación "div" en lenguaje ensamblador tiene un uso limitado ya que los cocientes que se pueden almacenar son muy pequeños. Además, al realizar una división, es necesario verificar que el divisor no sea cero para evitar errores en la ejecución del programa

**Explicación**
* La sección **.bss** se utiliza para reservar espacio en memoria para la variable 'resultado'.
* En la sección **.text** se declara el punto de entrada del programa con **_start** y se inicializan los registros BX, DX y AX como los valores 2, 0 y 8, respectivamente.
* Se realiza la división de AX entre BX utilizando la instrucción **div**.
* Al valor almacenado en AX se le suma 48, lo que convierte el resultado en su representación ASCII correspondiente.
* Luego se mueve el valor resultante a la variable **resultado**.
* Se utilizan las instrucciones de interrupción del sistema para imprimir el valor de **resultado** en pantalla y para finalizar la ejecución del programa.

### Resultados

Se obtiene la impresión de el resultado de la división entre los números 8 y 2, dando como resultado un 4 impreso en consola.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221076835-55458a70-9087-45c3-ae62-cccc6db01395.png" width="1000">
</p>

📝 **Nota:** En la imagen se muestra un '%' que se imprimía cada que ejecutaba el programa, sin importar lo que hiciera siempre se mostraba, pero no influía al resultado final de la práctica.

### Análisis
El resultado fue el esperado y se logró sin demasiadas complicaciones. Al final se muestra la impresión en consola del resultado de la división.

### Conclusiones
Es una operación sencilla y sin complicaciones si solamente se requiere de realizar la división de dos números enteros y obtener un resultado entero. Para trabajar con números decimales el código se podría complicar un poco más de lo normal. Pero después de todo, el desarrollo de la práctica cumplió con sus objetivos.

### Referencias
* División en lenguaje ensamblador. (2013, July 22). Cursos Gratis. https://conocimientosweb.net/dcmt/ficha19682.html
* ¿Como dividir en lenguaje ensamblador? (2018b, December 27). Stack Overflow En Español. https://es.stackoverflow.com/questions/225866/como-dividir-en-lenguaje-ensamblador