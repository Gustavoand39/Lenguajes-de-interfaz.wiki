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