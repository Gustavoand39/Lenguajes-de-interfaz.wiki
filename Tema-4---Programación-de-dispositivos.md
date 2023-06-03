# 4.1 El buffer de video en modo texto
Un buffer (o búfer en español) es un espacio de memoria dedicado al almacenamiento temporal de información, en el cual se guardan datos durante el tiempo de espera antes de ser procesados. El ejemplo más común de un buffer es el streaming, que es la ejecución de audio o video sin descargarlo a la computadora o dispositivo en el que se quiere utilizar, ya que de no utilizar un búfer de video la posibilidad de que se corte la reproducción por un problema en el ancho de banda es mayor.

El modo texto es un modo de video en el cual el contenido de la pantalla se representa por medio de caracteres en vez de pixeles individuales. La pantalla se muestra como un plano el cual contiene celdas de caracteres, cada una de las cuales almacena un carácter para desplegarlo. Generalmente los caracteres de los que se dispone al utilizar el modo texto son los caracteres ASCII.
El uso del modo texto se extendió mayormente durante los 70’s cuando las terminales de texto orientados a video empezaron a extenderse  volverse el estándar.

El uso del modo texto respecto al grafico permite un menor consumo de memoria, una manipulación de pantalla más rápida y requisitos de ancho de banda menores en uso remoto, aunque tiene la desventaja de que solo puede desplegar los caracteres predefinidos que posee, lo que es el mayor limitante para su uso.

Ensamblador utiliza el modo texto para desplegar en pantalla, por lo que aunque puede ser muy eficiente para el manejo de recursos, no puede tener interfaces amigables con el usuario.

# 4.2 Acceso a discos en lenguaje ensamblador
El acceso a discos desde ensamblador es complejo y requiere que se entiendan varios conceptos para poder utilizarlo.

El primero es que para poder escribir o leer desde un disco, se tiene que realizar en bloques de bytes y no byte por byte ya que el acceso implica movimientos mecánicos del disco y que la información en él se almacena por sectores. El proceso de acceso a disco  no es llevado a cabo por la UCP, ésta solo envía comandos a la interfaz que maneja la unidad de disco, la cual se encarga de leer o escribir información del área de acceso directo a memoria o DMA (Direct Memory Access), la cual es un espacio de memoria especial para estos procesos.

El segundo concepto importante es cómo está constituido un disco de almacenamiento. Los discos están conformados físicamente por discos a los que se les denomina caras, los cuales estan divididos en anillos concéntricos a los cuales se les denomina pistas (track) y está dividido en un numero determinado de sectores, los cuales son divisiones de las pistas.

![image](https://github.com/Gustavoand39/Lenguajes-de-interfaz/assets/111763968/a3b03e2d-a194-4438-b573-fd1b57e33034)

A continuacion, se presentan tres formas de utilizar el acceso a discos, siendo la primera lectura, la segunda escritura y la tercera calcular espacio libre en un disco.


AbsoluteRead:

Transfiere el contenido de uno o mas sectores del disco al buffer especificado, accesando directamente a los sectores lógicos. En caso de error, se enciende el bit de acarreo y AX contiene el código de error.
```

# 4.3 Programación del puerto serial
# 4.4 Programación del puerto paralelo
# 4.5 Programación híbrida
# 4.6 Programación de puerto USB
