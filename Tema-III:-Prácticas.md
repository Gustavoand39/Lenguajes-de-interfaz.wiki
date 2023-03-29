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
EL resultado se obtuvo sin dificultades. De esta manera vemos que con los conocimientos adquiridos hasta el momento, han sido de gran ayuda para entender cada vez más los siguientes problemas que se nos presenten.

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