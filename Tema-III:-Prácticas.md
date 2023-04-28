# Práctica No. 1 - Operación lógica AND

### Resumen
El código realizará una operación lógica AND entre dos valores, posteriormente, se convierte el resultado en su representación ASCII y será mostrada la cadena "El resultado es: " seguida del valor del resultado por pantalla.

### Objetivo
Conocer y aplicar el funcionamiento de realizar operaciones lógicas para ayudar a resolver pequeñas problematicas con ayuda de ensamblador.

### Introducción
El código presentado a continuación es un ejemplo de un programa en ensamblador que realiza una operación lógica y luego imprime el resultado por pantalla. Aunque puede parecer complicado debido a la complejidad del lenguaje ensamblador, el código es en realidad bastante sencillo y se compone de varias secciones que definen variables y constantes, seguidas de la sección principal donde se realiza la operación y se imprime el resultado.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/228392189-6dfc1780-acf0-4a48-a537-63741e2345d2.png" width="550">
</p>

Este programa realiza la operación AND entre los valores 2 y 1, y luego imprime el resultado por pantalla. La explicación es la siguiente:

* La sección .data es usada para definir variables y constantes, en este caso se define la cadena de caracteres "El resultado es: " y se le asigna el nombre msg. También se define el valor hexadecimal **0x0A** (que representa un salto de línea) y el valor hexadecimal **0x0D** (que representa un retorno de carro), son agregados a la cadena msg para que la impresión por pantalla tenga un formato adecuado. La variable lonmsg se define utilizando la directiva equ y representa la longitud de la cadena msg.
* La sección .bss se utiliza para definir variables no inicializadas, en este caso se define la variable resultado como un byte reservado para almacenar el resultado de la operación AND.
* La sección .text es donde se escribe el código principal del programa. La directiva global _start se utiliza para indicar el punto de inicio del programa.
* En la primera parte del código, se cargan los valores 2 y 1 en los registros al y bl respectivamente, y luego se realiza la operación AND entre ambos valores con la instrucción and al, bl.
* Luego, se agrega un 48 (valor ASCII del carácter '0') al registro al y se almacena el resultado en la variable resultado.
* Después se utiliza la interrupción 0x80 del sistema operativo para imprimir la cadena msg por pantalla con las siguientes instrucciones:
    * mov eax, 4
    * mov ebx, 1
    * mov ecx, msg
    * mov edx, lonmsg
    * int 0x80.
* Finalmente se utiliza nuevamente la interrupción 0x80 para imprimir el valor almacenado en la variable resultado por pantalla con algunas instrucciones parecidas a las anteriores.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/228391689-76f16a78-f288-4cf2-be36-fc59248c2956.png" width="1000">
</p>

### Análisis
El resultado se obtuvo sin dificultades. De esta manera vemos que con los conocimientos adquiridos hasta el momento, han sido de gran ayuda para entender cada vez más los siguientes problemas que se nos presenten.

### Conclusiones
En conclusión, el código presentado es un ejemplo básico de cómo se puede escribir un programa en lenguaje ensamblador para realizar una operación lógica y mostrar el resultado por pantalla. Una práctica sencilla de comprender sin tener que analizarla a profundidad para llegar a los resultados esperados.

### Referencias
* Las instrucciones del ensamblador. (n.d.). https://moisesrbb.tripod.com/unidad4.htm#unidad411

# Práctica No. 2 - Operación lógica OR

### Resumen
El programa realiza una operación lógica OR entre dos valores, convierte el resultado a su representación ASCII y lo muestra por pantalla junto con una cadena de caracteres.

### Objetivo
Conocer y aplicar el funcionamiento de realizar operaciones lógicas para ayudar a resolver pequeñas problematicas con ayuda de ensamblador.

### Introducción
Este código realiza una operación lógica OR entre dos valores y muestra el resultado por pantalla. El programa también utiliza varias secciones para definir variables y constantes, y utiliza conocimientos básicos adquiridos a lo largo de la materia.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/228394733-9e7c5c32-0669-4584-bd75-5b800d3cba13.png" width="550">
</p>

* En la sección .data se define una cadena de caracteres que se imprimirá por pantalla, "El resultado es: ", seguida de dos caracteres especiales (0x0A y 0x0D) que indican un salto de línea y un retorno de carro. La constante "lonmsg" se define utilizando la directiva "equ" y representa la longitud de la cadena de caracteres (el número de bytes que ocupa en memoria).
* En la sección .bss se reserva un byte de memoria para almacenar el resultado de la operación. La directiva "resb" indica que se reserva una cantidad de bytes, en este caso uno, y la etiqueta "resultado" se utiliza para referirse a esta posición de memoria en el código.
* En la sección .text se encuentra el código principal del programa, que comienza con la etiqueta "_start" y se marca como global para indicar que es la entrada principal del programa.
* En este caso, el programa realiza la operación lógica OR entre los valores 2 y 1, utilizando las instrucciones "mov" y "or" para cargar los valores en los registros y realizar la operación.
* Luego, se convierte el resultado de la operación a su representación ASCII sumando el valor 48 (que es el código ASCII del dígito 0) al registro "al", y se almacena el resultado en la posición de memoria reservada en la sección .bss utilizando la instrucción "mov".
* Después, se utiliza la interrupción del sistema operativo para imprimir la cadena de caracteres y el valor almacenado en la variable resultado por pantalla. Esto se hace mediante la carga de los registros "eax", "ebx", "ecx" y "edx" con los valores necesarios para realizar la interrupción del sistema operativo correspondiente.
* Finalmente, el programa termina con la interrupción del sistema operativo para salir del programa, que carga los registros "eax" y "ebx" con los valores necesarios y realiza la interrupción correspondiente para finalizar con la ejecución del programa.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/228394884-e1f3719b-09b4-4753-8d0c-4b0c0cd358c4.png" width="1000">
</p>

### Análisis
Al igual que el código anterior, es una práctica sumamente sencilla de resolver. Por lo tanto, no requiere de mucha comprensión para llegar a intuir al resultado al que deberemos llegar al final de la práctica.

### Conclusiones
En base a estas prácticas relativamente sencillas, se puede aprender cómo se pueden utilizar las operaciones lógicas en lenguaje ensamblador y cómo utilizarlas en problematicas sencillas de resolver con ayuda de dichas operaciones.

### Referencias
* Las instrucciones del ensamblador. (n.d.). https://moisesrbb.tripod.com/unidad4.htm#unidad411

# Práctica No. 3 - Par o impar

### Resumen
El código es un pequeño programa que verifica si un número es par o impar y muestra el resultado por pantalla utilizando interrupciones del sistema operativo. El programa utiliza la operación lógica AND para verificar si el número es par o impar y salta a diferentes etiquetas según el resultado obtenido.

### Objetivo
Aplicar conocimientos de saltos condicionales y de operaciones lógicas dando resolución a una pequeña problematica.

### Introducción
Las operaciones lógicas en lenguaje ensamblador son aquellas que trabajan con valores booleanos (0 y 1) o bits individuales de un número. Con ellas daremos resolución a un pequeño problema donde determinaremos si un número es par o impar, con ello, imprimiremos una cadena que defina dicho resultado.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/228396514-f631a3dd-d732-47e5-b43a-28623010a403.png" width="550">
</p>

* El programa comienza definiendo dos cadenas de caracteres, "Es par" y "Es impar", cada una seguida por los caracteres de nueva línea y retorno de carro.
* Se definen dos constantes que representan la longitud de cada cadena de caracteres.
* El programa entra en la sección del código principal y comienza en la etiqueta "_start". En esta sección, el programa carga los valores 7 y 1 en los registros al y bl, respectivamente.
* Luego, utiliza la operación lógica AND para verificar si el número en al es par o impar.
    * Si el número es par, el resultado será cero, lo que establece la bandera de cero (ZF) en 1.
    * Si el número es impar, el resultado será 1, lo que establece la bandera de cero en 0.
* A continuación, el programa utiliza la instrucción jz (jump if zero) para saltar a la etiqueta "espar" si la bandera de cero está establecida, es decir, si el número es par. Si la bandera de cero no está establecida, el programa salta a la siguiente instrucción, que muestra la cadena de caracteres "Es impar".
* En la etiqueta "espar", el programa muestra la cadena de caracteres "Es par" utilizando las interrupciones del sistema operativo. Luego, el programa salta a la etiqueta "salir".
* En la etiqueta "salir", el programa utiliza las interrupciones del sistema operativo para salir del programa.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/228396656-53a1fa29-eb6f-4599-9647-87c3d64bf075.png" width="1000">
</p>

### Análisis
En esta práctica hacemos uso de conocimientos pasados y recientes para resolver esta problematica que no es muy díficl de analizar y comprender, obteniendo los resultados imaginados y dando cumplimiento al objetivo planteado al comienzo.

### Conclusiones
En conclusión, el programa verifica si un número es par o impar y muestra el resultado por pantalla utilizando operaciones lógicas es un ejemplo práctico de cómo se pueden utilizar estas operaciones para resolver ciertos problemas. El código demuestra cómo se puede utilizar la operación lógica AND para verificar si un número es par o impar, y luego utiliza la instrucción JZ (Jump if Zero) para saltar a diferentes etiquetas según el resultado obtenido.

### Referencias
* NA

# Práctica No. 4 - If

### Resumen
Este código es un programa que realiza una comparación entre dos números y luego imprime un resultado en la consola. El programa utiliza las instrucciones básicas de ensamblador, como mov, cmp, jz, jnz, e int 0x80, para llevar a cabo estas operaciones. 

### Objetivo
Conocer y aplicar las estructuras de control en lenguaje ensamblador de manera similar a como sucedería en otros lenguajes de programación.

### Introducción
Las estructuras de control son herramientas fundamentales en la programación que permiten controlar el flujo de ejecución de un programa. Estas estructuras permiten tomar decisiones, repetir bloques de código y saltar a diferentes partes del programa en función de ciertas condiciones. En este caso, el tema tratará sobre la estructura de control "IF".

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/233521888-779256d0-9cfe-4782-b1e4-c2e37b0dc064.png" width="550">
</p>

A continuación se describe el código línea por línea:

* Las primeras dos líneas definen una sección de datos no inicializados (.bss) y una variable llamada "resultado" de un byte de tamaño para almacenar el resultado de la comparación.
* Las siguientes líneas definen la sección de texto y declara la etiqueta _start como el punto de entrada del programa.
* Los comandos mov eax, 5 y mov ebx, 9 mueven los valores 5 y 9 a las variables eax y ebx, respectivamente.
* La línea cmp eax, 6 compara el valor de eax con el valor 6.
* Si eax es igual a 6, se salta a la etiqueta "funcionif" mediante la instrucción "jz funcionif". Si no es igual, salta a la etiqueta "funcionelse" mediante la instrucción "jnz funcionelse".
* La etiqueta "funcionif" mueve el valor 1 a la variable ebx.
* La etiqueta "funcionelse" mueve el valor 0 a la variable ebx.
* La etiqueta salir agrega 48 al valor de ebx (para convertirlo en el código ASCII correspondiente al número) y mueve el valor de ebx a la variable resultado.
* Las siguientes líneas utilizan la llamada al sistema int 0x80 para imprimir el valor de la variable resultado en la consola. Primero, mueven los valores 4 y 1 a eax y ebx, respectivamente (que indican que el sistema operativo debe escribir en la consola). Luego, mueven el valor de resultado a ecx y el valor 1 a edx (que indican la longitud de los datos a escribir y que solo se escribirá 1 byte).
* Finalmente, se utiliza la llamada al sistema int 0x80 nuevamente para salir del programa. eax se establece en 1 para indicar que el programa se está cerrando y ebx se establece en 0 para indicar que no se produjo un error.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/233521595-e2b03a97-6630-4af0-875d-0b8f49619c95.png" width="1000">
</p>

### Análisis
Aplicar los conocimientos para resolver esta pequeña problematica fue muy sencilla, logrando cumplir el objetivo y obteniendo los resultados esperados satisfactoriamente.

### Conclusiones
Este programa demuestra cómo se pueden utilizar las instrucciones básicas de ensamblador para realizar operaciones aritméticas simples y comenzar a utilizar "estructuras de control" en este tipo de lenguaje. Si bien este programa es simple, sirve como un buen ejemplo de cómo se pueden utilizar las herramientas de programación de bajo nivel para lograr tareas específicas y cómo se pueden utilizar estas habilidades para programar aplicaciones de sistemas operativos de bajo nivel.

### Referencias
* NA

# Práctica No. 5 - For

### Resumen
Este código utiliza un bucle for para realizar operaciones aritméticas y luego imprimir el resultado en la consola. El programa utiliza instrucciones como mov, and, sub y add, junto con llamadas al sistema, para realizar estas operaciones y al finalizar obtener una suma.

### Objetivo
Conocer y aplicar las estructuras de control en lenguaje ensamblador de manera similar a como sucedería en otros lenguajes de programación.

### Introducción
Las estructuras de control son herramientas fundamentales en la programación que permiten controlar el flujo de ejecución de un programa. Estas estructuras permiten tomar decisiones, repetir bloques de código y saltar a diferentes partes del programa en función de ciertas condiciones. En este caso, el tema tratará sobre la estructura de control "For".

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/233523310-c40a7a12-5252-47a4-b703-7cebf478c8bb.png" width="550">
</p>

A continuación se detalla el funcionamiento del código:

* En primer lugar, el programa define una sección de datos y declara una variable llamada "resultado".
* Se define una sección de texto y declara una etiqueta _start como el punto de entrada del programa.
* El programa comienza moviendo el valor 3 a la variable ecx, y luego mueve los valores 0 y 3 a las variables eax y ebx, respectivamente.
* A continuación, el programa entra en un bucle for, que realiza varias operaciones aritméticas con los valores de ecx y ebx. Esto con la finalidad de sumar solamente los número impares (1 y 3).
    * El bucle comprueba si ecx y ebx tienen algún bit en común utilizando la operación and, y si es así, resta 2 de ebx.
    * Luego, el bucle agrega el valor de ecx a eax, y utiliza la instrucción loop para repetir el bucle hasta que ecx se vuelve cero.
* Después de salir del bucle, el programa agrega el valor ASCII correspondiente a eax, lo mueve a la variable resultado, y lo imprime en la consola utilizando una llamada al sistema int 0x80.
* Finalmente, el programa sale mediante otra llamada al sistema int 0x80.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/233521691-55368e24-a36f-49bb-883c-4df3442e7661.png" width="1000">
</p>

### Análisis
Conocer más acerca de este tema resulta sencillo en la teoría y en la práctica, por lo que, los resultados esperados y obtenidos fueron exitosos.

### Conclusiones
En conclusión, el código proporciona una forma eficiente de realizar operaciones aritméticas y controlar el flujo de ejecución mediante estructuras de control como los bucles for. Aunque puede ser difícil de leer y entender para los programadores no familiarizados con el lenguaje ensamblador, proporciona un mayor control sobre el hardware y la memoria del sistema, lo que lo hace útil en aplicaciones de bajo nivel y de alto rendimiento. Con nuestro conocimiento adquirido hasta el momento, es suficiente para entender este tema sin mucha complicación.

### Referencias
* NA

# Práctica No. 6 - Procedimiento

### Resumen
En esta práctica se verá el funcionamiento de los procedimientos en ensamblador, realizando la impresión de un mensaje para notar su influencia en el flujo de ejecución del código y cómo puede ayudarnos a reutilizar código o evitar tener que escribir código repetitivo.

### Objetivo
Conocer el funcionamiento de los Procedimientos en NASM y aplicarlos en la resolución de una problemática.

### Introducción
Los procedimientos son bloques de código que realizan una tarea específica y se utilizan para estructurar programas más grandes en secciones más manejables y reutilizables. Son útiles para hacer que los programas sean más modulares y fáciles de mantener, ya que se pueden definir una vez y reutilizar en diferentes partes del programa. Además, los procedimientos permiten que el código sea más legible, ya que los bloques de código repetitivos se pueden encapsular en procedimientos con nombres descriptivos.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/235034888-8ea16afd-8d2e-4c3b-ba9a-30937efa56a5.png" width="550">
</p>

* Primero, en la sección .data, se definen dos mensajes msg1 y msg2.
    * Cada mensaje está seguido por los caracteres 0xA y 0xD, que representan los caracteres de nueva línea y de retorno de carro respectivamente.
    * El byte final de cada mensaje se establece en cero (0) para indicar el final del mensaje.
* La longitud de cada mensaje se calcula utilizando la directiva equ y la etiqueta $, que representa la dirección actual en la que se encuentra el ensamblador.
* En la sección .text, se define la etiqueta "imprime" que contiene la llamada al sistema write para imprimir en la consola. La llamada al sistema write se realiza mediante la interrupción 0x80 del kernel de Linux.
    * La instrucción "ret" devuelve el control al llamador, es decir, cuando es llamado se ejecuta el bloque de código y regresa justo a donde fue llamado.
* En la etiqueta _start, se carga la dirección de msg1 en el registro ecx y la longitud de msg1 en edx.
* Luego se llama a la etiqueta imprime para imprimir el mensaje msg1.
* Después, se carga el valor 1 en el registro eax, que indica la llamada al sistema exit. Se carga el valor 0 en el registro ebx y se realiza una interrupción 0x80 para salir del programa.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/235031086-f442ed94-6fe1-4b37-8693-eceb9c82c789.png" width="1000">
</p>

### Análisis
Obtener el resultado final con el esperado fue sencillo, logrando imprimir un mensaje para dar muestra del funcionamiento de los Procedimientos en NASM.

### Conclusiones
El uso de procedimientos ofrece numerosas ventajas en términos de modularidad, legibilidad y reutilización del código. Los procedimientos permiten encapsular bloques de código repetitivos en una única función con un nombre descriptivo, lo que hace que el código sea más legible y fácil de mantener. Además, los procedimientos pueden ser definidos una vez y reutilizados en diferentes partes del programa, lo que ahorra tiempo y esfuerzo a la hora de programar.

### Referencias
* NA

# Práctica No. 7 - Macro

### Resumen
Este código muestra cómo imprimir mensajes en la consola utilizando las llamadas al sistema proporcionadas por el sistema operativo. También se utiliza una macro definida por el usuario para simplificar la impresión de mensajes en la consola.

### Objetivo
Conocer y aplicar los Macros en NASM facilitando la impresión de mensajes.

### Introducción
Los macros son una característica importante en la programación en ensamblador que permite la definición de código reutilizable. Un macro es un conjunto de instrucciones que se pueden definir en una sola línea y que se pueden llamar múltiples veces en diferentes partes del programa. Se pueden utilizar para encapsular código repetitivo o para definir instrucciones personalizadas que no están incluidas en la lista de instrucciones nativas.

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/235036207-a7c63638-8c9c-4e18-85df-b0dcf65d05ba.png" width="550">
</p>

En este código, se define una macro "imprime" que simplifica la impresión de mensajes en la consola.

* La macro toma dos argumentos: el primer argumento es el mensaje que se desea imprimir, y el segundo argumento es la longitud del mensaje.
* La macro "imprime" utiliza la misma llamada al sistema write que hemos estado usando, pero se han simplificado las instrucciones.
    * En lugar de tener que escribir las cuatro instrucciones de la llamada al sistema write cada vez que se quiere imprimir un mensaje, ahora se puede llamar a la macro imprime y pasar los argumentos necesarios.
* La sección .data define dos mensajes (msg1 y msg2) y sus longitudes (len1 y len2).
    * El salto de línea y retorno de carro se indican con los caracteres ASCII 10 y 13 respectivamente, que son códigos para estos caracteres en la tabla ASCII.
* En la sección .text, se utiliza la macro "imprime" dos veces para imprimir los mensajes definidos en la sección .data. Para ello, se pasan ambos argumentos que son requeridos para que el macro pueda ejecutarse.
* Después de imprimir los mensajes, el programa finaliza su ejecución de la misma manera que conocemos, utilizando la llamada al sistema exit.

### Resultados
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/235031310-d9df1252-ffd5-4978-a597-e71832ba422d.png" width="1000">
</p>

### Análisis
Los resultados fueron satisfactorios y se da cumplimiento al objetivo de la práctica.

### Conclusiones
Los macros son una herramienta muy útil que permiten simplificar la escritura de código y aumentar la legibilidad y mantenibilidad del mismo. Al definir una serie de instrucciones que se pueden llamar múltiples veces, los macros eliminan la necesidad de escribir código repetitivo y reducen la cantidad de líneas de código que deben ser escritas manualmente.

### Referencias
* How do i define macros in NASM x86. (n.d.). Stack Overflow. https://stackoverflow.com/questions/65935606/how-do-i-define-macros-in-nasm-x86