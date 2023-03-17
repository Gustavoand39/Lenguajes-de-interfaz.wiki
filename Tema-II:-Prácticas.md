# Práctica No. 1 - Medio sumador en Minecraft

### Resumen
Se ha realizado una compuerta lógica donde se han aplicado los conocimientos básicos de las compuertas lógicas llevado al videojuego de Minecraft, aclarando su funcionamiento y mostrando los resultados finales con su respectiva tabla de verdad.

### Objetivo
Conocer el funcionamiento de las compuertas lógicas básicas haciendo un Medio Sumador dentro del videojuego Minecraft. Se desarrollará por completo el mecanismo de cada una de las compuertas lógicas que lo conforman para poner a prueba el conocimiento adquirido a lo largo de nuestra carrera.

### Introducción
Se explicará el funcionamiento del Medio Sumador con un ejemplo realizado dentro de un videojuego, aplicando los conocimientos básicos de las compuertas lógicas, ya que este hace uso de las compuertas AND, NOT y OR, por lo que se deberán implementar y para comprobar el funcionamiento del Sumador se comprobarán los resultados obtenidos con los de su tabla de verdad.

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

En este caso, se ha realizado cada una de las compuertas lógicas que conforman el medio sumador. Este incluye:
* 2 compuertas NOT.
* 3 compuertas AND.
* 1 compuerta OR.

Con ayuda de dos palancas estaremos ingresando los bits de entrada dentro de la compuerta, estas activarán el mecanismo y mostrarán los resultados de 'sum' y 'carry'. Por ejemplo, si en la palanca B la activamos, la compuerta NOT invertirá la señal convirtiendo el 1 en un 0 y viceversa. La siguiente compuerta que es la AND, debe recibir ambas señales de entrada en 1 para que su salida también sea 1. En cuanto a la compuerta OR, su salida será de 1 cuando al menos una de sus entradas sea 1.

Conociendo lo anterior, un medio sumador es un circuito lógico digital que realiza la suma binaria de dos bits. Este circuito consta de dos entradas (A y B) y dos salidas (S y C). La salida S corresponde al resultado de la suma de los dos bits de entrada, mientras que la salida C representa el acarreo generado por la suma de los dos bits de entrada.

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
La práctica se realizó con éxito, comparando los resultados al ejecutar el mecanismo dentro del videojuego se puede confirmar que la tabla de verdad del Medio Sumador y los vistos del mecanismo son correctas, podemos corroborar entonces que funciona a la perfección nuestro Medio Sumador. Por lo tanto y para concluir, el uso de las compuertas lógicas en esta práctica es correcto.

### Conclusiones
Hacer este tipo de prácticas relacionadas con el mundo de los videojuegos siempre es algo grandioso desde mi punto de vista, ya que de esta manera podemos juntar el aprendizaje con algo que disfrutamos, como lo es el jugar videojuegos. Realizar esta práctica hizo reafirmar mis conocimientos en el funcionamiento de las compuertas lógicas y no fue una práctica para nada difícil de realizar, para mí fue divertida.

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
Se realiza la suma de dos números en lenguaje ensamblador haciendo uso de la instrucción '**add**' que nos ayudará a obtener el resultado de dicha suma. Conociendo cada vez más nuevas operaciones que podemos realizar en lenguaje ensamblador.

### Objetivo
Obtener el resultado entre la suma de dos números enteros y mostrar el resultado en consola. Además, conocer el uso de la instrucción '**add**' y cuál es su funcionamiento usándolo en una sencilla práctica.

### Introducción
En esta práctica estaremos comenzando con las operaciones básicas que se pueden hacer en lenguaje ensamblador, en este caso, se realizará la suma de dos números y obtendremos dicho resultado, el cual será impreso en la salida de consola del sistema. Una práctica sencilla, pero que tiene su grado de dificultad según el resultado que nos propongamos a obtener.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221327903-d8a3f143-47d5-4261-b8c2-b260d47fdcd6.png" width="700">
</p>

**add**

Es utilizada para realizar la suma entre dos operandos y almacenar el resultado en el primer operando.

**Section .data**
* Esta sección la utilizamos para declarar variables y datos. En este ejemplo, solo se define la variable llamada 'resultado', que es un byte (db) que contiene un valor inicial de '0'.
* Los caracteres seguidos son especiales (10 y 13) que representan un salto de línea y un retorno de carro respectivamente.

**Section .text**
* Es donde se encontrará el código principal del programa. Aquí definimos la función '_start' que es donde estará la entrada al programa.
* La primera parte del código consiste en realizar la suma de dos números (2 y 3) utilizando las instrucciones de 'mov' y 'add' con sus respectivos registros.
* Luego se suma el valor de 48 al resultado de la suma para obtener el valor ASCII correspondiente a dicho resultado.
* Se almacena el valor en la variable 'resultado'.
* Se hace uso de la función 'write' del sistema operativo para poder imprimir el contenido de la variable 'resultado'.
    * Se hace uso de los valores 4, 1 y 1 en los registros 'eax', 'ebx' y 'edx' respectivamente, y se carga la dirección de memoria de la variable 'resultado' en el registro 'ecx'.
* La instrucción 'int 0x80' se utiliza para llamar la función 'write'.
* Finalmente, se termina el programa haciendo uso de la función 'exit' del sistema operativo.
* Se cargan los valores 1 y 0 en los registros 'eax' y 'ebx'.
* Se llama la función 'exit' para finalizar el programa.

### Resultados

Los resultados son los esperados, logrando la impresión en consola del resultado, producto de sumar dos números enteros. La instrucción de 'add' es muy sencilla de comprender y no es una práctica que requiera de demasiada habilidad y comprensión. Por lo tanto, la conclusión de esta práctica fue exitosa.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221327959-4ff9147a-de07-405b-a329-57267e44b926.png" width="1000">
</p>

📝 **Nota:** En la imagen se muestra un '%' que se imprimía cada que ejecutaba el programa, sin importar lo que hiciera siempre se mostraba, pero no influía al resultado final de la práctica.

### Análisis
La práctica concluyó de buena manera y se presentaron los resultados esperados en primera instancia. Al querer realizar que el resultado de la suma soportara dos dígitos en lugar de uno fue algo más complicado de realizar, pero como introducción a las operaciones matemáticas fue una buena práctica para entender su funcionamiento en este lenguaje.

### Conclusiones
Es un programa muy sencillo de realizar y su vez complicado por la intención de querer soportar más dígitos en los resultados, ya que su complejidad radica en tener que convertir el resultado a su representación en ASCII, esto será en mi opinión, la parte más difícil del código. Pero a su vez, te hace reflexionar en su solución, cosa que en otros lenguajes no sucede, siendo mucho más fácil de resolver este tipo de problemáticas.

### Referencias
* Programación en lenguaje ensamblador/Primeros conceptos - Wikilibros. (n.d.). https://es.wikibooks.org/wiki/Programaci%C3%B3n_en_lenguaje_ensamblador/Primeros_conceptos
* Mendoza-Soto, J. L. (2020a, October 30). Instrucciones INC, DEC, ADD y SUB para lenguaje ensamblador en EMU 8086 [Video]. YouTube. https://www.youtube.com/watch?v=hyfbD_PhVc8&feature=youtu.be

<br>

# Práctica No. 4 - Resta en Ensamblador

### Resumen
Práctica donde se realizará la operación de una resta entre dos números enteros y su resultado será impreso en la consola del sistema. Conociendo un poco más de las diferentes operaciones que se pueden hacer en lenguaje ensamblador.

### Objetivo
Conocer otra de las tantas operaciones disponibles en lenguaje ensamblador y conocer un poco del uso de la instrucción 'sub' con una práctica corta, poniendo en práctica su ejecución y uso.

### Introducción
Se describe brevemente el funcionamiento del código para obtener el resultado de una resta entre dos números. Exponiendo línea a línea su explicación y mostrando los resultados obtenidos.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221339462-deb14c1d-9581-42c1-a3f7-6a0c162ecf6d.png" width="700">
</p>

**sub**

La instrucción 'sub' en ensamblador es una abreviatura de "subtract" (restar en español) y se utiliza para restar un valor de otro en una operación aritmética. Su uso es similar a la instrucción 'add' vista anteriormente en la práctica pasada.

**Section .data**
* Definimos la variable 'resultado' como una cadena de caracteres que contiene un texto, seguido de un carácter especial (10) para un salto de línea y carácter (13) para un retorno de carro.

**Section .text**
* Definimos el punto de entrada del programa con '_start'.
* Movemos el valor 8 y 5 a los registros 'eax' y 'ebx', respectivamente.
* Restamos el valor de 'ebx' a 'eax'.
* Agregamos el valor 48 para obtener el resultado en su valor numérico en ASCII.
* Almacenamos el valor resultante en la variable 'resultado'.
* Configuramos los registros para llamar la función del sistema 'write'.
    * EAX = 4: Código de llamada del sistema para la función 'write'.
    * EBX = 1: Descriptor de archivo para la salida estándar.
    * ECX La dirección de la palabra resultado.
    * Finalmente se realiza una interrupción para salir.
* Ahora hacemos uso de la función del sistema 'exit' para finalizar la ejecución del programa.

### Resultados

Obtenemos el resultado de restar el número 5 al número 8, obteniendo como resultado el valor de 3, como se puede ver a continuación: 
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221331341-09461156-8d55-453d-a35c-9c66de66358f.png" width="1000">
</p>

### Análisis
El resultado inicial fue el esperado, logramos restar un número a otro, pero al intentar restar un número más grande a otro y obtener un resultado negativo es un poco más difícil de lo esperado, de esta forma podemos seguir viendo que realizar programas sencillos en otros lenguajes, ahí son fáciles de programar, pero aquí se siguen tornando difíciles, pero el resultado principal fue logrado y visto en los resultados mostrados.

### Conclusiones
El lenguaje ensamblador puede ser mucho más difícil de entender porque representa un nivel de complejidad mucho más alto, realizar este tipo de prácticas nos pueden ayudar seguir comprendiendo este mundo que es totalmente distinto a lo que estamos acostumbrados. Pero sin lugar a duda, prácticas de este tipo siempre resultan ser desafiantes según el resultado que deseamos obtener.

### Referencias
* Mendoza-Soto, J. L. (2020a, October 30). Instrucciones INC, DEC, ADD y SUB para lenguaje ensamblador en EMU 8086 [Video]. YouTube. https://www.youtube.com/watch?v=hyfbD_PhVc8&feature=youtu.be

<br>

# Práctica No. 5 - Multiplicación

### Resumen
En este trabajo se realiza la multiplicación entre dos números, obteniendo así su resultado en consola. Es un programa similar a las prácticas pasadas, solo que, en esta ocasión, cambiando la operación.

### Objetivo
Comprender como obtener el resultado entre dos números que son multiplicados, así como, saber un poco el funcionamiento de la palabra '**mul**' y sus características, aplicando el conocimiento en una pequeña práctica donde se pondrán a prueba los conocimientos adquiridos durante su desarrollo.

### Introducción
Al igual que en prácticas anteriores en este tema, se realizará un programa donde se multipliquen dos números, se obtenga el resultado de dicha multiplicación y se muestre en consola.

### Metodología

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220955640-1d658348-fc52-4870-b03c-4b692df4c23c.png" width="700">
</p>

**mul**

La palabra mul en ensamblador es una instrucción que se utiliza para realizar la multiplicación de dos números enteros sin signo.
La sintaxis de la instrucción varía según la arquitectura de la CPU, pero en general toma uno o más operandos y multiplica su contenido, almacenando el resultado en un registro específico.

**Explicación**

El código realiza una serie de operaciones matemáticas y luego imprime el resultado en consola. A continuación, se explicará el código línea por línea:

* La primera línea define la sección de datos llamada '**.bss**' y se declara una variable llamada 'resultado' que se trata de un byte reservado (resb) para contener un solo valor.
* La siguiente línea define una sección de código llamada '**.text**' y declara que la función "**_start**" sea global, esto indica que es la función de inicio del programa.
* Dentro de las siguientes líneas de código se realiza la multiplicación de dos números. Primero, se mueve el número 3 al registro AX y luego se mueve el número 3 al registro CS. En seguida, se multiplica el contenido de AX y CX, lo que produce el resultado de 9, este será almacenado en los registros DX y AX.
* Se agrega el número 48 al contenido del resultado, al agregar este número hará que el resultado de la multiplicación sea convertido a su representación en ASCII.
* Ahora se mueve el contenido de AX a la variable "resultado" definida en un inicio.
* Ahora llamaremos la función del sistema de escritura 'write' con las siguientes líneas:
    * **EAX = 4:** Código de llamada del sistema para la función 'write'.
    * **EBX = 1:** Descriptor de archivo para la salida estándar.
    * **ECX** La dirección de la palabra resultado.
    * Finalmente realiza una interrupción para salir.
* Después de imprimir el resultado, se realiza una llamada del sistema para 'exit' y poder salir del programa.

### Resultados

Se obtiene el resultado de multiplicar dos números 3 entre sí, dicho resultado es de 9 y es el mostrado en la imagen siguiente:
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221066659-36b53e5e-29b7-4781-ac7e-84a390f5e940.png" width="1000">
</p>

📝 **Nota:** En la imagen se muestra un '%' que se imprimía cada que ejecutaba el programa, sin importar lo que hiciera siempre se mostraba, pero no influía al resultado final de la práctica.

### Análisis
Realizar esta práctica fue sencilla ya que no requería de demasiada lógica de programación y los resultados fueron los esperados sin ningún contratiempo.

### Conclusiones
Este tipo de prácticas parecen sencillas, pero al tratarse de lenguaje ensamblador nos podemos dar cuenta que hasta la línea más simple de programar en otros lenguajes se puede tornar complicada. Pero siempre se pueden superar los contratiempos que surjan y podemos dar por concluida esta práctica.

### Referencias
* Operadores Aritméticos. (n.d.). http://sistel.xp3.biz/microprocesadores/clases_ejemplos/masm/masm_op_aritmeticos.html

<br>

# Práctica No. 6 - División en Ensamblador

### Resumen
La práctica consiste en dividir dos números y mostrar su resultado en consola, teniendo ya un mejor conocimiento del uso de los registros de los que disponemos en ensamblador. Es una práctica similar a las prácticas vistas anteriormente en este tema por lo que no será nada nuevo de afrontar.

### Objetivo
Conocer el uso de la palabra div y aprender a realizar divisiones en ensamblador. Con esta práctica terminaremos las operaciones básicas que podremos hacer dentro del lenguaje ensamblador y cada vez nos acercaremos más al entendimiento básico del lenguaje.

### Introducción
Esta práctica trata de obtener el resultado de dividir dos números enteros y obtener un resultado para imprimir en consola. Haciendo uso de la palabra **div** para realizar dicha operación y tratando de aplicar ya nuestros conocimientos sobre lo aprendido en prácticas anteriores.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221072903-710d3621-bd2b-4f77-aed9-ff5ed6eba904.png" width="700">
</p>

**div**

La palabra "div" es una instrucción de lenguaje ensamblador que se utiliza para realizar operaciones de división en una computadora. Además, cabe destacar que la operación "div" en lenguaje ensamblador tiene un uso limitado ya que los cocientes que se pueden almacenar son muy pequeños. Además, al realizar una división, es necesario verificar que el divisor no sea cero para evitar errores en la ejecución del programa

**Explicación**

* La sección **.bss** se utiliza para reservar espacio en memoria para la variable 'resultado'.
* En la sección **.text** se declara el punto de entrada del programa con **_start** y se inicializan los registros BX, DX y AX como los valores 2, 0 y 8, respectivamente.
* Se realiza la división de AX entre BX utilizando la instrucción **div**.
* Al valor almacenado en AX se le suma 48, lo que convierte el resultado en su representación ASCII correspondiente.
* Luego se mueve el valor resultante a la variable **resultado**.
* Se utilizan las instrucciones de interrupción del sistema para imprimir el valor de **resultado** en pantalla y para finalizar la ejecución del programa.

### Resultados

Se obtiene la impresión del resultado de la división entre los números 8 y 2, dando como resultado un 4 que fue impreso en la consola.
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
* ¿Como dividir en lenguaje ensamblador? (2018, December 27). Stack Overflow En Español. https://es.stackoverflow.com/questions/225866/como-dividir-en-lenguaje-ensamblador

# Práctica No. 7 - Desplazamiento a la izquierda

### Resumen
La práctica consistirá en desplazar a la izquierda a un bit en una cantidad determinadas de veces según lo indique el operando fuente. Mostrando en consola los resultados que pueda arrojar dicho desplazamiento y comprendiendo su funcionamiento.

### Objetivo
Comprender el funcionamiento de la instrucción de desplazamiento, ya sea a la derecha o izquierda. Aplicando conocimientos adquiridos hasta el momento para un mejor entendimiento de varios conocimientos previos y actuales.

### Introducción
Se ejecutarán instrucciones vistas en prácticas pasadas, donde en esta ocasión se tratará de mover un bit n cantidad de veces hacia un lateral, donde se reflejará un resultado diferente al inicial para mostrar los cambios que puede provocar en el mismo.

En cuanto a la instrucción "shl" (shift left), es una operación aritmética que desplaza los bits de un operando hacia la izquierda y rellena los bits vacíos con ceros.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/222860294-890e21b2-eea1-42b2-9dc0-b84773cc5360.png" width="600">
</p>

* En esta ocasión, se siguen implementando instrucciones básicas vistas en prácticas pasadas, por lo que, no se explicaran en detalle. (Para ello ver prácticas pasadas para entender dichas instrucciones).
* Movemos un 2 al registro ebx.
* Realizamos un desplazamiento a la izquierda de un byte con la instrucción SHL. Esto multiplica el valor de ebx por 2^2 (4), por lo que ahora ebx contiene el valor de 8.
* Agregamos un 48 para convertir el resultado de ebx a su equivalente en ASCII.
* Hacemos las instrucciones típicas para imprimir el resultado en consola.
* Finalmente salimos del programa.

### Resultados

Se obtiene la impresión que habíamos previsto, en consola se muestra un 8, resultado del desplazamiento del registro ebx que contenía un 2 hacia la izquierda en un byte.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/222861022-3660cedf-03c3-402d-9bdb-71003166b3b3.png" width="1000">
</p>

### Análisis
El resultado fue el esperado sin demasiadas complicaciones, es una instrucción bastante sencilla de comprender y de aplicar, por lo que, el objetivo de esta práctica fue exitoso y ahora conocemos un poco más del desplazamiento de bytes hacia la izquierda.

### Conclusiones
Con este tipo de prácticas se comprueba que los conocimientos básicos ya se han dominado en su totalidad, por lo que no es muy difícil entender nuevas instrucciones, y esta instrucción no fue para nada difícil, fue sencilla de comprender y de aplicar los conocimientos sin demasiadas complejidades.

### Referencias
* 2.14 Desplazamiento y rotación. (2018, November 12). Lenguajes De Interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-14-desplazamiento-y-rotacion/

# Práctica No. 8 - Desplazamiento a la derecha

### Resumen
La práctica consistirá en desplazar a la derecha un bit n cantidad de veces según lo indique el operando fuente. Mostrando en consola los resultados que pueda arrojar dicho desplazamiento y comprendiendo su funcionamiento.

### Objetivo
Comprender el funcionamiento de la instrucción de desplazamiento, ya sea a la derecha o izquierda. Aplicando conocimientos adquiridos hasta el momento para un mejor entendimiento de varios conocimientos previos y actuales.

### Introducción
Se ejecutarán instrucciones vistas en prácticas pasadas, donde en esta ocasión se tratará de mover un bit n cantidad de veces hacia un lateral, donde se reflejará un resultado diferente al inicial para mostrar los cambios que puede provocar en el mismo.

La instrucción "shr" (shift right), es una operación aritmética que desplaza los bits de un operando hacia la derecha y rellena los bits vacíos con ceros o unos, dependiendo del valor del bit más significativo antes del desplazamiento.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/222863452-03a17a11-5822-4767-b74c-163f2bcefd8e.png" width="600">
</p>

* En esta ocasión, se siguen implementando instrucciones básicas vistas en prácticas pasadas, pero a diferencia de ellas, esta vez ocuparemos de un par de líneas más para poder imprimir el salto de línea y el retorno de carro, cosa que en prácticas pasadas lo hacíamos de diferente manera.
* Se declara la variable ln en la sección .data que contiene el salto de línea (10) y el retorno de carro (13).
* Se declara una variable que funciona como constante que especifica la longitud de los caracteres de salto de línea y retorno de carro.
* Movemos un 8 al registro ebx.
* Realizamos un desplazamiento a la derecha de un byte con la instrucción SHL. Esto divide el valor de ebx por 2, por lo que ahora ebx contiene el valor de 4.
* Agregamos un 48 para convertir el resultado de ebx a su equivalente en ASCII.
* Hacemos las instrucciones típicas para imprimir el resultado en consola. Además de imprimir el salto de línea y el retorno de carro que declaramos en un comienzo. La variable "ln" se imprimirá en la pantalla utilizando la longitud especificada por "lonln".
* Finalmente salimos del programa.

### Resultados

Se obtiene la impresión que habíamos previsto desde un comienzo, en consola se muestra un 4, resultado del desplazamiento del registro ebx que contenía el valor de 8 hacia la derecha en un byte.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/222864002-a80c0aa3-0a13-4961-9394-62687b5cb194.png" width="1000">
</p>

### Análisis
Al igual que en la práctica anterior, el resultado fue el esperado y sin demasiadas complicaciones, pudiendo completar la práctica en poco tiempo.

### Conclusiones
Al completar la práctica anterior, esta desde luego no fue para nada complicada ya que en esencia es la misma práctica, solo que esta vez recorriendo hacia la derecha el byte, en lugar de hacia la izquierda. Aplicando correctamente ambos desplazamientos sin demasiada complejidad y completando el objetivo de dicha práctica.

### Referencias
* 2.14 Desplazamiento y rotación. (2018, November 12). Lenguajes De Interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-14-desplazamiento-y-rotacion/

# Práctica No. 9 - Rotación a la izquierda

### Resumen
En esta práctica se muestra el funcionamiento de la instrucción de rotación, dicha instrucción puede ser aplicada tanto a la izquierda como a la derecha al igual que la instrucción de desplazamiento. Mostrando los efectos que aplica al usarlo con algunos registros que contienen algún número.

### Objetivo
Comprender el funcionamiento de la instrucción de rotación. Aplicando conocimientos pasados para reforzar y comprender dichos conocimientos y, adquiriendo otros nuevos.

### Introducción
Se ejecutarán varias instrucciones vistas en prácticas pasadas, donde en esta ocasión se tratará de rotar un byte hacia la izquierda que tiene un valor inicial utilizando la instrucción "rol", dicho resultado final será impreso a través de consola para conocer el efecto que tuvo dicha rotación.

La instrucción "rol" (rotate left), es una operación aritmética que desplaza los bits de un operando hacia la izquierda y traslada el bit más significativo al bit menos significativo. Si se produce un acarreo (carry), el bit menos significativo se establece en 1, de lo contrario se establece en 0.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/222868399-ae88b7cc-c9eb-4310-b9e6-2ddfde023716.png" width="600">
</p>

* En la sección ".data" se definen tres cadenas de caracteres: "Titulo de la práctica", "El mensaje del resultado" y el salto de línea con su retorno de carro.
* En la siguiente sección se reserva un byte para almacenar el resultado de la rotación.
* Se realiza la rotación a la izquierda de un byte que contiene el valor inicial de 128 utilizando la instrucción de "rol bl, 1".
* Se suma un 48 al resultado obtenido para obtener su equivalente en ASCII.
* Se muestran los tres mensajes definidos al comienzo:
    * El título de la práctica.
    * El mensaje de "El resultado es".
    * El salto de línea con el retorno de carro.
* Finalmente se realiza una llamada al sistema para salir del programa.

### Resultados

Se muestran los resultados obtenidos de imprimir las diferentes cadenas de caracteres y el resultado de rotar un byte hacia la izquierda.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/222869327-108020df-0f14-452d-b376-77808599c8eb.png" width="1000">
</p>

### Análisis
El resultado es el esperado, obteniéndolo sin muchas complicaciones. Además, se cumple el reto propuesto de unir la práctica del "Hola Mundo" con esta, obteniendo en el resultado final una cadena de caracteres que especifica el nombre de la práctica y otra donde define el resultado.

### Conclusiones
Es una práctica algo difícil de entender en un inicio, pero tampoco es demasiado compleja de comprender al final. Se cumple el objetivo inicial de la práctica y se logra resolver el reto planteando, de esta manera podemos concluir que la práctica inicial del "Hola Mundo" sirvió mucho y no fue difícil integrarlo en esta práctica.

### Referencias
* 2.14 Desplazamiento y rotación. (2018, November 12). Lenguajes De Interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-14-desplazamiento-y-rotacion/

# Práctica No. 10 - Rotación a la derecha

### Resumen
En esta práctica se muestra el funcionamiento de la instrucción de rotación, dicha instrucción puede ser aplicada tanto a la izquierda como a la derecha al igual que la instrucción de desplazamiento. Mostrando los efectos que aplica al usarlo con algunos registros que contienen algún número.

### Objetivo
Comprender el funcionamiento de la instrucción de rotación. Aplicando conocimientos pasados para reforzar y comprender dichos conocimientos y, adquiriendo otros nuevos.

### Introducción
Se ejecutarán varias instrucciones vistas en prácticas pasadas, donde en esta ocasión se tratará de rotar un byte hacia la derecha que tiene un valor inicial utilizando la instrucción "ror", dicho resultado final será impreso a través de consola para conocer el efecto que tuvo dicha rotación.

La instrucción "ror" (rotate right), es una operación aritmética que desplaza los bits de un operando hacia la derecha y traslada el bit menos significativo al bit más significativo. Si se produce un acarreo (carry), el bit más significativo se establece en 1, de lo contrario se establece en 0.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/222869400-eaa001c9-b163-4de6-a91e-2fec33dc02b3.png" width="600">
</p>

* En la sección ".data" se definen tres cadenas de caracteres: "Titulo de la práctica", "El mensaje del resultado" y el salto de línea con su retorno de carro.
* En la siguiente sección se reserva un byte para almacenar el resultado de la rotación.
* Se realiza la rotación a la derecha de un byte que contiene el valor inicial de 128 utilizando la instrucción de "ror bl, 1".
* Se suma un 48 al resultado obtenido para obtener su equivalente en ASCII.
* Se muestran los tres mensajes definidos al comienzo:
    * El título de la práctica.
    * El mensaje de "El resultado es".
    * El salto de línea con el retorno de carro.
* Finalmente se realiza una llamada al sistema para salir del programa.

### Resultados

Al igual que en la práctica anterior, se obtiene el resultado esperado y se observa el resultado final de realizar la rotación a la derecha en la consola.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/222869444-61ddceef-eff4-4316-a77f-769cb40947a6.png" width="1000">
</p>

### Análisis
El resultado es el esperado, obteniéndolo sin muchas complicaciones. Además, se cumple el reto propuesto que al igual que en la práctica anterior es de unir la práctica del "Hola Mundo" con esta, obteniendo en el resultado final una cadena de caracteres que especifica el nombre de la práctica y otra donde define el resultado. Esto para indicar algo más de información útil y que no solo imprimamos el resultado sin más.

### Conclusiones
Con ayuda de esta práctica y de la anterior, queda mucho más claro cómo funciona la instrucción de rotación y los efectos que tendrá al usar dicha instrucción, así como cada día más nos adaptados al lenguaje ensamblador, realizando prácticas sencillas a la par que complejas para resolver pequeñas problemáticas que se nos plantean.

### Referencias
* 2.14 Desplazamiento y rotación. (2018, November 12). Lenguajes De Interfaz. https://ittlenguajesdeinterfaz.wordpress.com/2-14-desplazamiento-y-rotacion/

# Práctica No. 11 - Entrada de datos en consola

### Resumen
El código permite al usuario ingresar un número y muestra en pantalla un mensaje que indica el número ingresado. Para ello, se definen variables para almacenar los mensajes y el número en la sección de datos. Luego, se utilizan llamadas al sistema para imprimir los mensajes y leer el número ingresado por el usuario.

### Objetivo
Crear un programa más completo que permita realizar cálculos matemáticos simples con los números ingresados por el usuario. 

### Introducción
El siguiente código es una implementación simple en lenguaje ensamblador que permitirá al usuario ingresar un número y mostrarlo en pantalla junto con un mensaje predefinido. El programa se ejecutará en la consola y utilizará llamadas al sistema para realizar operaciones de entrada y salida de datos.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/224213879-cc526a2d-105e-43d9-a2f4-bdeb7bc55fec.png" width="600">
</p>

**Sección de datos**

* **Msg1:** Es una cadena de caracteres que contiene el mensaje "Introducir un numero" y un carácter de nueva línea (representado por 10 en código ASCII).
* **Msg1Len:** Es una constante que se define utilizando el operador equ. Esta constante almacena la longitud de la cadena Msg1.
* **Msg2:** Es una cadena de caracteres que contiene el mensaje "El numero que ingresaste es: ".
* **Msg2Len:** Es una constante que se define utilizando el operador equ. Esta constante almacena la longitud de la cadena Msg2.
* **Msg3:** Es un carácter de nueva línea (representado por 10 en código ASCII).
* **numero:** Es una variable que se utiliza para almacenar el número ingresado por el usuario.

**Sección de texto**

* El punto de entrada del programa es la etiqueta _start.
* La primera instrucción mov eax, 4 carga el valor 4 en el registro eax, que indica que se va a realizar una llamada al sistema para imprimir un mensaje en la salida estándar.
* La instrucción mov ebx, 1 carga el valor 1 en el registro ebx, que indica que se va a imprimir en la salida estándar (stdout).
* La instrucción mov ecx, Msg1 carga la dirección de memoria de la cadena Msg1 en el registro ecx, que es el argumento que se pasa a la llamada al sistema.
* La instrucción mov edx, Msg1Len carga el valor de la constante Msg1Len en el registro edx, que indica la longitud del mensaje a imprimir.
* La instrucción int 0x80 realiza la llamada al sistema para imprimir el mensaje en la salida estándar.
* Las siguientes instrucciones realizan lo mismo que las anteriores, pero para imprimir los mensajes Msg2 y Msg3 y el número ingresado por el usuario.

Finalmente, las instrucciones mov eax, 1; mov ebx, 0; int 0x80 realizan una llamada al sistema para salir del programa, devolviendo el valor 0 al sistema operativo.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/224213734-0959d0ff-ec75-48cc-8679-ff5134fc3ea5.png" width="1000">
</p>

### Análisis
En general, este código es una buena introducción a la forma en que se realizan operaciones de entrada y salida. Los resultados fueron excelentes y se logró imprimir el resultado en base al numero ingresado por el usuario en consola, pero se requiere una mayor atención para comenzar a comprender mejor estos programas más complejos.

### Conclusiones
El código muestra cómo leer un número ingresado por el usuario desde la consola. Para ello, se definen variables en la sección de datos para almacenar los mensajes y el número, y se utilizan llamadas al sistema para imprimirlos y leer el número ingresado por el usuario.

Este código puede ser útil como base para programas más complejos que requieran entrada y salida de datos. Sin embargo, puede ser necesario dedicar más tiempo a su aprendizaje y desarrollo de habilidades en su uso.

### Referencias
* No se usaron referencias

# Práctica No. 12 - Salto incondicional

### Resumen
La práctica siguiente es un programa en lenguaje ensamblador que define dos cadenas de caracteres y dos etiquetas, una de las cuales contiene una instrucción de salto incondicional. El programa imprime la segunda cadena de caracteres en la pantalla y luego sale del programa. El programa utiliza llamadas al sistema a través de la interrupción 0x80 para realizar la salida.

De esta manera nos introduciremos al tema de los saltos condicionales e incondicionales.

### Objetivo
Conocer, aplicar y mostrar el funcionamiento de los saltos condicionales e incondicionales.

### Introducción
La instrucción "jmp" en lenguaje ensamblador es una instrucción de salto que se utiliza para transferir el control del programa a otra sección de código. Esta instrucción puede ser incondicional, lo que significa que siempre se realiza el salto a la dirección especificada, o condicional, lo que significa que solo se realiza el salto si se cumple cierta condición. El uso adecuado de la instrucción "jmp" es fundamental en la programación en lenguaje ensamblador, ya que permite la creación de estructuras de control de flujo de programa y mejora significativamente la eficiencia del código.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/225508455-5fcbc574-13e5-4319-8158-9ba4447248e0.png" width="600">
</p>

* El programa comienza con una sección de datos donde se definen dos cadenas de texto: "Etiqueta 1" y "Etiqueta 2". Cada cadena se define como una serie de caracteres seguida de los caracteres de salto de línea (10) y retorno de carro (13) que indican el final de la línea.
* Se definen dos constantes usando la directiva "equ": "lonmsg1" y "lonmsg2". Estas constantes se usan más adelante en el programa para determinar la longitud de cada cadena.
* Después de la sección de datos, hay una sección "bss", que es un área de memoria reservada para datos no inicializados. En este programa, la sección bss se usa para reservar memoria adicional para el programa, aunque en este caso no se usa.
* La sección "text" contiene el código real del programa. La función "_start" es la función principal del programa, y la primera instrucción en ella es un salto incondicional a la etiqueta2.
* La función etiqueta1 imprime la cadena "Etiqueta 1" en la pantalla, mientras que la función etiqueta2 imprime la cadena "Etiqueta 2".
* Cada función utiliza la misma secuencia de instrucciones para imprimir la cadena correspondiente en la pantalla: se carga el número 4 en el registro "eax" para indicar que se va a llamar a la función de sistema "write", se carga el número 1 en el registro "ebx" para indicar que se va a escribir en la salida estándar (la pantalla), se carga la dirección de la cadena correspondiente en el registro "ecx", se carga la longitud de la cadena correspondiente en el registro "edx", y finalmente se llama a la función de sistema con la instrucción "int 0x80".
* Después de imprimir ambas cadenas en la pantalla, el programa llama a la función de sistema "exit" para finalizar la ejecución del programa.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/225492491-22497121-8a26-48bd-a576-5542417acc77.png" width="1000">
</p>

### Análisis
La práctica se realizó correctamente y se obtuvieron los resultados esperandos, mostrando la funcionalidad de de los saltos incondicionales y cuál es su funcionamiento con una práctica muy sencilla.

### Conclusiones
En este código, se muestra cómo utilizar la instrucción "jmp" para saltar a una etiqueta específica y continuar la ejecución del programa. Este código proporciona un buen ejemplo de cómo se pueden utilizar las instrucciones y las etiquetas en ensamblador para realizar tareas específicas en un programa como lo serían dichos saltos, y de esta manera vemos un primer vistazo a su uso.

### Referencias
* NA

# Práctica No. 13 - Salto condicional

### Resumen
Esta práctica es un programa en lenguaje ensamblador que realiza una división entre dos números y muestra el resultado en la pantalla. Si el segundo número es cero, mostrará un mensaje de error de "No es posible dividir entre cero". Haciendo uso de saltos condicionales para llevar a cabo dicha operación y comprobación.

### Objetivo
Conocer, aplicar y mostrar el funcionamiento de los saltos condicionales e incondicionales.

### Introducción
Los saltos condicionales en ensamblador son instrucciones que permiten desviar el flujo del programa a una dirección de memoria específica basándose en el resultado de una comparación entre dos valores. Estos saltos se utilizan comúnmente en el control de flujo de un programa para realizar decisiones basadas en ciertas condiciones.

En esta práctica usaremos la comparación de "Jump if Equal" para comprobar si el segundo número es un cero o no.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/225510932-60df9934-8e30-4b02-bed2-84300a6e3ada.png" width="600">
</p>

* En la sección .data se define una cadena de caracteres "msg" que contiene el mensaje de error que se mostrará si el segundo número es cero. También se define "lonmsg" como la longitud de la cadena "msg".
* En la sección .bss se reserva un byte de memoria para almacenar el resultado de la división.
* En la sección .text se define la parte principal del programa.
* La etiqueta "_start" indica el comienzo del programa.
* El primer conjunto de instrucciones mueve los valores a los registros necesarios para realizar la división. En este caso, se mueve el valor 2 al registro ebx, que es el divisor en la división.
* Luego, se realiza una comparación para determinar si el divisor es cero. Si es así, salta a la etiqueta "escero" que muestra el mensaje de error.
* Si el divisor no es cero, se ejecuta la instrucción "div ebx", que divide el valor almacenado en el registro eax por el valor almacenado en ebx.
* Después de la división, se agrega el valor 48 al registro ebx para convertir el resultado de la división en un carácter ASCII correspondiente al dígito numérico obtenido. El resultado se almacena en la memoria reservada en la sección .bss.
* Luego, se usa la interrupción 0x80 para mostrar el resultado en la pantalla. Se mueve el valor 4 al registro eax para indicar que se utilizará la función de salida estándar (stdout). Se mueve el valor 1 al registro ebx para indicar que se va a escribir en la salida estándar. Se mueve la dirección de memoria de la variable "resultado" al registro ecx para obtener el valor del resultado. Finalmente, se mueve el valor 1 al registro edx para indicar que se escribirá un byte en la salida estándar.
* Si el divisor es cero, el programa salta a la etiqueta "escero". Allí, se utilizan instrucciones similares a las mencionadas anteriormente para mostrar el mensaje de error.
* Después de mostrar el resultado o el mensaje de error, el programa salta a la etiqueta "salir". Allí, se utilizan instrucciones para salir del programa. En este caso, se mueve el valor 1 al registro eax para indicar que se utilizará la función de salida de programa. Se mueve el valor 0 al registro ebx para indicar que se ha completado el programa correctamente.
* Finalmente, se utiliza la interrupción 0x80 para salir del programa.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/225492547-aa322d9a-f1e0-4b8d-b21d-996dcdc4d56b.png" width="1000">
</p>

### Análisis
Se analizó el funcionamiento de los saltos condicionales mostrando el efecto que tienen en determinadas ocasiones, para de esta manera, desviar el control de flujo del programa y hacer que sucedan determinadas cosas, logrando el objetivo de la práctica.

### Conclusiones
Este código es un ejemplo de cómo se pueden utilizar diferentes instrucciones y técnicas en ensamblador para desarrollar un programa sencillo, pero funcional y útil. Los saltos condicionales también son utilizados en este código para desviar el flujo del programa en caso de que ocurra una división por cero y de alguna manera evitarla. En conclusión, este código ilustra cómo se pueden aplicar diferentes técnicas de programación en ensamblador para desarrollar programas básicos y funcionales.

### Referencias
* NA

# Práctica No. 14 - División con entrada de datos

### Resumen
Esta práctica es un pequeño programa en lenguaje ensamblador que muestra cómo solicitar al usuario un dividendo, realizar una división y mostrar el resultado. Si el divisor es cero, el programa muestra un mensaje de error. El código utiliza varias llamadas al sistema para interactuar con el usuario y realizar las operaciones aritméticas necesarias para llevar a cabo la operación matemática.

### Objetivo
El programa tiene como objetivo solicitar al usuario un dividendo, realizar una división y mostrar el resultado en pantalla.

### Introducción
El programa deberá solicitar al usuario un dividendo, realizar una división y mostrar el resultado. Además, debe manejar la situación en la que el divisor es cero, mostrando un mensaje de error al usuario. El código utiliza varias llamadas al sistema para interactuar con el usuario y realizar las operaciones aritméticas necesarias.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/225514168-46ef9157-d5df-40ed-b63b-55203152e198.png" width="600">
</p>

* La sección ".data" contiene dos cadenas de caracteres, "msg1" y "msg2". "msg1" es una cadena de caracteres que se utiliza para solicitar al usuario que ingrese el dividendo. "lnmsg1" es una etiqueta que se utiliza para calcular la longitud de "msg1". "msg2" es una cadena de caracteres que se utiliza para informar al usuario que no es posible dividir entre cero. "lnmsg2" es una etiqueta que se utiliza para calcular la longitud de "msg2".
* La sección ".bss" contiene dos variables que se utilizan para almacenar el dividendo "num" y el resultado de la división "resultado". Ambas variables tienen una longitud de un byte, ya que solo se espera un número de un solo dígito.
* La sección ".text" es donde se escribe el código real.
* El programa comienza en la etiqueta "_start". El primer paso es mostrar el mensaje "Ingrese el dividendo:" al usuario utilizando la llamada al sistema "write". El descriptor de archivo "1" (ebx) se utiliza para enviar la salida al terminal del usuario. El mensaje en sí mismo se encuentra en la ubicación de memoria "msg1" (ecx), y su longitud se encuentra en la etiqueta "lnmsg1" (edx).
* Luego, el programa solicita al usuario que ingrese un número utilizando la llamada al sistema "read" (eax = 3). El descriptor de archivo "1" (ebx) se utiliza para leer la entrada del usuario desde el teclado. El número se almacena en la ubicación de memoria "num" (ecx). Se lee solo un byte ya que se espera que el usuario ingrese un solo dígito.
* El siguiente paso es convertir el valor ingresado en "num" de ASCII a su valor numérico real. Esto se hace restando 48 del valor ASCII (el valor ASCII del dígito '0') utilizando la instrucción "sub eax, 48".
* El programa verifica si el divisor es cero. Si es cero, se muestra un mensaje de error utilizando la llamada al sistema "write" con la cadena de caracteres "msg2" y su longitud "lnmsg2". Si el divisor no es cero, se realiza la división utilizando la instrucción "div".
* El resultado se almacena en el registro "eax", que luego se convierte de vuelta a ASCII agregando 48 al valor. El resultado convertido se almacena en la ubicación de memoria "resultado".
* Por último, se muestra el resultado al usuario utilizando la llamada al sistema "write", la ubicación de memoria de "resultado" y su longitud.
* El programa luego salta a la etiqueta "salir" y finaliza con la llamada al sistema "exit".

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/225492646-44d1e53f-d3ac-4f2e-88f1-f7237508bcb8.png" width="1000">
</p>

### Análisis
Una práctica sencilla y compleja a la vez que permite aplicar lo aprendido en prácticas pasadas, permitiendo realizar un programa sencillo donde deberemos pedir al usuario un número y posteriormente dividirlo. De esta manera logrando la impresión en pantalla del resultado o de un mensaje en caso de que el divisor sea un cero.

### Conclusiones
Este programa es útil para comprender cómo funcionan las llamadas al sistema y cómo se realizan operaciones aritméticas simple. El código es un buen ejemplo de cómo se puede utilizar el ensamblador para realizar tareas específicas y controlar el sistema operativo y los recursos del hardware de una manera muy precisa.

Este programa es un buen ejemplo de cómo el ensamblador puede ser utilizado para interactuar directamente con la CPU y el sistema operativo.

### Referencias
* NA