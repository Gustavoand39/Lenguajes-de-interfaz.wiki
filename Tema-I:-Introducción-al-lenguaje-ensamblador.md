# 1.1 Importancia de la programación en lenguaje ensamblador
### Lenguaje ensamblador
Es un lenguaje de bajo nivel utilizado para programar directamente en el lenguaje máquina de un procesador. El hecho de ser de bajo nivel significa que está muy de cerca de la forma en que la computadora entiende y ejecuta las instrucciones, lo que permite ser más rápido y eficiente que los lenguajes de alto nivel (Python, Java, JavaScript, Kotlin, etc.), pero también implica que será más difícil de leer y escribir. Por lo general, se utiliza para tareas muy específicas que requieren de un control más preciso y donde la velocidad sea más óptima.

![Programador](https://i.blogs.es/4fbb63/remote/450_1000.webp)

**Características**
* Control sobre el uso de registros y de la memoria.
* Capacidad de realizar operaciones aritméticas y lógicas de bajo nivel.
* Interacción directa con el hardware del sistema.
* Escritura de código más eficiente y rápido.
* Mayor dificultad en el desarrollo y lectura del código.

**Importancia y usos**
* Optimización de código.
* Sistemas embebidos.
* Reversión de ingeniería.
* Entendimiento profundo del hardware.

**📝 Nota:** Es importante saber que el lenguaje ensamblador es específico para cada arquitectura de procesador, por lo que, intentar ejecutar un código en otro procesador deberá contar con una previa adaptación.

# 1.2 El procesador y sus registros internos
### Componentes principales de una computadora
* **Unidad Central de Procesamiento (CPU):** Es el cerebro de la computadora, se encarga de ejecutar las instrucciones del software.
* **RAM (Random Access Memory):** Es la memoria temporal de la computadora donde se almacenan los datos y programas mientras se están utilizando.
* **Disco duro:** Es el almacenamiento principal de la computadora.
* **Tarjeta madre:** Es la placa principal donde todos los componentes están conectados y que permiten la comunicación entre ellos.
* **Tarjeta gráfica:** Se encarga de procesar y mostrar la información que aparece en pantalla.
* **Fuente de poder:** Provee y regula la energía que necesitan los componentes.
* **Monitor:** Muestra la información en pantalla.
* **Dispositivos de entrada y salida:** Son los dispositivos usados para lograr la interacción entre el usuario y la computadora.

![Procesador](https://sites.google.com/site/lgiao2018/_/rsrc/1538115880043/unidad-1/1-2-el-procesador-y-sus-registros-internos/q2.jpg)

### Componentes de la CPU
1. **Registros:** Son áreas pequeñas de memoria ubicadas dentro de la CPU donde se almacena de manera temporal los datos que están siendo procesados.
2. **Unidades aritméticas y lógicas (ALU):** Realiza operaciones matemáticas y lógicas (sumas, restas, multiplicaciones, etc.).
3. **Unidad de control:** Coordina las operaciones dentro del CPU y dicta el orden que deben seguir las instrucciones.
4. **Buses de datos:** Son los canales que permiten la comunicación y transferencia de datos/comandos entre las diferentes parte de la CPU.
5. **Arquitectura:** Define la forma de funcionar de la CPU, entre las más importantes son:
   * Arquitectura Von Neumann. (1946)
   * Arquitectura Harvard. (1950)
   * Arquitectura CISC. (1960s-1970s)
   * Arquitectura RISC (1980s)
   * Arquitectura VLIW (1980s-1990s)
   * Arquitectura EPIC (1990s-2000s)
   * Arquitectura x86 (1978-presente)

# 1.3 La memoria principal (RAM)
Es un tipo de memoria utilizada para almacenar temporalmente los datos y programas utilizados en un momento dado. Su funcionamiento es muy sencillo: cuando se enciende el equipo, el sistema operativo y los programas se cargan desde el disco duro hacía la RAM, lo que le permite al CPU acceder y procesar los datos de manera rápida. Es importante remarcar que es un tipo de memoria volátil, es decir, al apagar el equipo la información y datos almacenados se perderán, por lo que es necesario guardar los datos en el disco duro u otro almacenamiento externo.

![Memoria RAM](https://images.unsplash.com/photo-1542978709-19c95dc3bc7e?ixlib=rb-4.0.3&ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&auto=format&fit=crop&w=774&q=80)

### Características
* **Capacidad:** La cual se mide en Gigabytes (GB).
* **Velocidad:** Frecuencia con la que se pueden acceder a los datos que almacena, la cual se mide en MHz o GHz.
* **Latencia:** Tiempo en el que tarda la memoria en responder a una solicitud de datos.
* **Configuración:** Se puede configurar en módulos o barras individuales.

### Tipos de memorias RAM
* SRAM.
* DRAM.
* SDRAM.
* DDR.
* DDR2 SDRAM.
* DDR3 SDRAM.
* DDR4 (versión más actual y más vendida).
* DDR5 y LPDDR5 (versiones más recientes).

# 1.4 Concepto de interrupciones
Las interrupciones son unas señales que la CPU recibe para detener temporalmente la ejecución de una tarea para atender otra más urgente. Estas interrupciones podrían ser causadas por diversas razones y fuentes, como el teclado o ratón.
Cuando se recibe una interrupción, la CPU guarda el estado actual y comienza a ejecutar un programa llamado "Control de interrupciones", este determina la fuente de la interrupción y elige el software adecuado para manejarla.
Cuando la interrupción ha sido manejada, la CPU regresa al estado anterior y continúa con la ejecución de la tarea interrumpida. Este proceso se realiza de manera muy rápida y esto permite que múltiples tareas sean atendidas simultáneamente.

Las interrupciones permiten al sistema operativo y a los programas responder de manera eficiente y garantizan un mejor uso del tiempo de procesamiento. Sin ellas, un programa o tarea deberá esperar a que un evento sea completado antes de poder continuar, lo que resulta en un rendimiento ineficiente.

![Interrupciones](http://3.bp.blogspot.com/-Uf0gZhKprrE/UwaR0YsYlkI/AAAAAAAACFA/6ACpSlcC6Lg/s1600/interrupcion1.jpg)

### Tipos de interrupciones
* **De hardware:** Generadas por dispositivos externos al CPU.
* **De software:** Generadas por el propio software.
* **De nivel alto:** Tienen una alta prioridad y son manejadas de forma inmediata por la CPU.
* **De nivel bajo:** Tienen una baja prioridad y son manejadas en el orden que llegan.
* **De servicios:** Proporcionan un servicio específico a la CPU.
* **De tiempo:** Son generadas por un timer interno a la CPU, indican que ha transcurrido un tiempo específico.

# 1.5 Llamadas a servicios del sistema
Es un mecanismo por el cual un programa solicita servicios al sistema operativo, lo que le permite interactuar con los recursos del sistema y el hardware. Estos servicios pueden incluir acceso a archivos, impresión de información en pantalla, gestión de memoria, gestión de procesos, entre otros.

Cuando un programa necesita un servicio del sistema operativo, hace una llamada a servicios del sistema utilizando una interfaz específica. La llamada a servicios es recibida por la CPU, que a su vez la envía al sistema operativo. El sistema operativo ejecuta el servicio solicitado y luego envía una respuesta al programa que hizo la llamada.

![Llamadas](https://ittlenguajesdeinterfaz.files.wordpress.com/2018/11/img5.png?w=292&h=284)

Las llamadas al sistema comúnmente usan una instrucción especial de la CPU que causa que el procesador transfiera el control a un código privilegiado (generalmente es el núcleo), previamente especificado. Esto permite al código privilegiado especificar donde va a ser conectado, así como el estado del procesador.

Algunos ejemplos de llamadas son:
* **Open():** Abrir un archivo.
* **Read():** Leer los datos del archivo.
* **Write():** Para escribir datos en el archivo.
* **Fork():** Para crear un proceso hijo.
* **Execve():** Para ejecutar un programa en el sitema.

![Direccionamientos](https://2.bp.blogspot.com/-Z4eQtSzmI3Q/WMsIbEvsJkI/AAAAAAAAAew/cufWumAApYM0wwv1rQQPIF02vqTcpnJtACLcB/s400/tipos%2Bde%2Bllamadas.jpg)

# 1.6 Modos de direccionamiento
Son los diferentes métodos que se utilizan para especificar la ubicación de un dato o dirección en la memoria. Hay varios modos de direccionamiento, y cada uno de ellos define una manera diferente de asignar direcciones a los datos en la memoria.

Diferentes arquitecturas de computadores varían mucho en cuanto al número de modos de direccionamiento que ofrecen desde el hardware. Eliminar los modos de direccionamiento más complejos podría presentar una serie de beneficios, aunque podría requerir de instrucciones adicionales, e incluso de otro registro.

Algunos de los más comunes son:
1. **Direccionamiento directo:** Asigna un dirección única y fija a cada posición de memoria. Solo se puede acceder a la posición mediante su dirección.
2. **Direccionamiento indirecto:** Permite que una dirección apunte a otra dirección de la memoria, en lugar de a los datos.
3. **Direccionamiento relativo:** Una dirección es definida en relación a la dirección actual del procesador.
4. **Direccionamiento absoluto:** Utiliza una dirección fija para acceder a un dato.
5. **Direccionamiento virtual:** El sistema operativo asigna direcciones virtuales a los programas, en lugar de direcciones físicas en la memoria.

# 1.7 Proceso de ensamblado y ligado
Consiste en dos etapas principales en la creación de un programa ejecutable a partir de un lenguaje de bajo nivel, como lo es el ensamblador.

1. **Ensamblado:** Es el proceso de traducción de código fuente a un formato el cual es el código objeto. Este código contiene instrucciones en lenguaje de máquina y direcciones simbólicas, pero que no está listo para ejecutarse.
Los tipos de ensamblador incluyen:
    * **Ensamblador de bajo nivel:** Trata directamente con el código máquina y es más rápido y eficiente en términos de recursos. Pero requieren de mayor conocimiento y habilidad técnicas para ser usados.
    * **Ensamblador de nivel medio:** Utiliza una sintaxis más cercana al lenguaje de programación de alto nivel, lo que permite escribir una sintaxis más fácil de leer y entender.
    * **Ensamblador de alto nivel:** Proporciona una sintaxis mucho más fácil de entender y escribir, lo que los hace más accesibles a quienes no tienen conocimientos profundos en la arquitectura de la computadora.

2. **Ligado:** Este proceso toma múltiples archivos objeto y los combina en un solo archivo ejecutable. Durante el proceso, las direcciones simbólicas se resuelven con direcciones de memoria reales y se incluyen bibliotecas necesarias para la ejecución.
Hay dos tipos de ligadores:
    * **Ligadores estáticos:** Crean un archivo ejecutable independiente que contiene todas las secciones y recursos necesarios para su ejecución.
    * **Ligadores dinámicos:** Crean un archivo que depende de bibliotecas externas para su ejecución. Contiene las direcciones de las bibliotecas requeridas, pero no las incluye directamente.

# 1.8 Desplegado de mensajes en el monitor
Todos los gráficos y el texto que se muestran en el monitor se escriben en la RAM de visualización de video, para después enviarlos al monitor mediante el controlador de video. El controlador de video es en sí un microprocesador de propósito especial, que libera a la CPU principal del trabajo de controlar el hardware de video.

Un monitor de pantalla de cristal líquido (LCD) digital directo recibe un flujo de bits digitales directamente desde el controlador de video, y no requiere del barrido de trama.

![Desplegado de mensajes](https://1.bp.blogspot.com/-KCGdWbgYHBU/WMsjVhpjF3I/AAAAAAAAAfs/6C47laLK1r8kLNMY5fYe54_fwJFb48l2ACLcB/s1600/1.8.JPG)

# Práctica No. 1 - Configuración del entorno de programación

### Resumen
En esta práctica, se realizó la configuración del entorno de programación en Linux. Primero aprendimos algunos comandos básicos para saber movernos en la terminal de Linux, después se instaló el editor de texto (en mi caso fue VS Code) y seguido de esto se instalaron las dependencias/paquetes necesarios para programar en lenguaje ensamblador. Para comprobar que todo funcionara, se realizó el típico “Hola Mundo” y se ejecutó en la terminal.

### Objetivo
Familiarizarse con el entorno de programación que estaremos trabajando en la materia y realizar su configuración para programar en lenguaje ensamblador, así como aprender los comandos básicos de la terminal.

### Introducción
La razón de esta práctica es comprender como estaremos usando el entorno de programación para realizar las distintas prácticas. Además de configurarlo para comenzar a hacer uso del mismo.

### Metodología
Para comenzar, se instalará el editor de texto VS Code, para ello debemos dirigirnos a la página oficial y descargar el archivo con la extensión ‘**.deb**’.
![image](https://user-images.githubusercontent.com/111763968/218611956-8c8d05af-18df-4fd8-9b3c-21ab7d0c85fd.png) <br><br>

Abriremos una terminal donde se encuentra descargado el archivo y ejecutaremos la siguiente línea de comando ‘**sudo dpkg -i nombre_archivo.deb**’ para instalar el editor de texto. Nos pedirá ingresar nuestra contraseña para poder continuar con la instalación.
![image](https://user-images.githubusercontent.com/111763968/218612058-e5d28462-c3c5-4e30-a951-47eb5c0011bf.png) <br><br>

A continuación, instalaremos el ensamblador NASM, para ello, en la terminal escribiremos la siguiente línea “**sudo apt-get install nasm**”, nos pedirá nuestra contraseña de usuario y comenzará la instalación. <br>
![image](https://user-images.githubusercontent.com/111763968/218612092-6e69f0f2-cfef-4f1a-834a-d816c9bff27d.png) <br><br>

Ahora nos dirigiremos al editor de texto y crearemos un nuevo archivo que cuente con la extensión ‘**.asm**’. Una vez creado el archivo, colocaremos el siguiente código que mostrará el mensaje de “Hola Mundo”.
![image](https://user-images.githubusercontent.com/111763968/218612134-7f05dc51-d9c4-4ac8-ba31-9503c4b36a83.png) <br><br>

En la terminal, escribiremos los comandos que están en pantalla para crear el archivo ejecutable y poder mostrar nuestro “**Hola Mundo**” en pantalla.
![image](https://user-images.githubusercontent.com/111763968/218612184-c470637e-26d4-4df7-b06c-9107441984e4.png) <br><br>

### Resultados
Ahora solo nos falta ejecutar el archivo ejecutable que se creó y listo, nuestro primer Hola Mundo estará terminado y será mostrado en consola.
![image](https://user-images.githubusercontent.com/111763968/218612237-15a7b590-8f82-475f-9662-5a4af9a46291.png) <br><br>

### Análisis
La práctica concluyó de excelente manera sin ninguna complicación. Como resultado, obtuvimos la impresión de nuestro Hola Mundo en consola y de esta manera sabremos que hemos hecho las configuraciones de nuestro entorno de buena manera.

### Conclusiones
El entorno de Linux puede llegar a ser algo diferente con respecto a Windows, pero afortunadamente, hay una comunidad muy grande que ofrece ayuda en internet, con esto es muy fácil realizar la mayoría de acciones con seguir unos simples pasos, esto si ya estás familiarizado un poco. Al realizar esta práctica, se reforzaron los conocimientos sobre cómo manejar la terminal de manera básica, así como un primer vistazo a lo que es el lenguaje ensamblador usando NASM y como trabajar con el código, a su vez, a como ejecutarlo.

### Referencias
* A., D. (2020, May 2). Visual Studio Code, instala este editor de código abierto en Ubuntu 20.04. Ubunlog. https://ubunlog.com/visual-studio-code-editor-codigo-abierto-ubuntu-20-04/ 
* Autodidacta, F. (2021, April 23). Instalar NASM y hacer hola mundo en Lubuntu 18.04 [Video]. YouTube. https://www.youtube.com/watch?v=OAIlaq1oiZU&feature=youtu.be

**Documento**:  <br>
[Practica1 - Configuracion_entorno.pdf](https://github.com/Gustavoand39/Lenguajes-de-interfaz/files/10727816/Practica1.-.Configuracion_entorno.pdf)