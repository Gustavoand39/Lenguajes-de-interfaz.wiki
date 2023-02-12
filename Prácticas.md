# Práctica 1: Configuración del entorno

## Instalación de editor de texto (VS Code).

1. Se descarga VS Code en su extensión **.deb**:

<img src="https://user-images.githubusercontent.com/111763968/218332923-b6bacae7-a6ca-48a9-bcb2-5936416b69b1.png" width="1000"><br>

2. Se abre una terminal en la ruta donde se descargó el archivo:

<img src="https://user-images.githubusercontent.com/111763968/218332983-727a38da-6345-40a3-88f6-3c9c6f7e1507.png" width="1000"><br>


3. Se ejecuta el siguiente comando '**sudo dpkg -i archivo.deb**' para instalar el archivo descargado:

<img src="https://user-images.githubusercontent.com/111763968/218333043-3bc8fca7-d2a0-403a-9d8e-33b4859a5503.png" width="1000"><br>

## Instalación de NASM
NASM (Netwide Assembler) es un ensamblador de código abierto para sistemas operativos x86 y x64. Se utiliza para crear programas de bajo nivel y se enfoca en la eficiencia y la portabilidad. NASM es compatible con una amplia gama de formatos de archivo y ofrece una sintaxis clara y concisa.

**Instalación**
1. Para instalar NASM, solamente debemos abrir una terminal donde ejecutamos la siguiente línea '**sudo apt-get install nasm**':

<img src="https://user-images.githubusercontent.com/111763968/218333770-1d50abe3-eb31-4605-aa9c-cb77c5c3c2ea.png" width="1000"><br>

## Nuestro primer Hola Mundo
1. Para probar que ya podemos ejecutar lenguaje ensamblador, crearemos un archivo que tenga la extensión '**.asm**' con ayuda de VS Code y que contendrá el siguiente código:

<img src="https://user-images.githubusercontent.com/111763968/218333974-220f09cd-2464-4d96-86fd-ab31208290e3.png" width="1000"><br>

2. Abriremos una terminal donde se encuentra ubicado el archivo anteriormente creado y ejecutaremos las dos siguientes líneas de comandos que nos ayudarán a crear el archivo ejecutable:
    * **nasm -f elf hola.asm**
    * **ld -m elf_i386 hola.o -o hola**

<img src="https://user-images.githubusercontent.com/111763968/218334480-96a3cfb3-08e0-4391-9dee-3bc939ade7c9.png" width="1000"><br>

3. Ejecutaremos el archivo ejecutable que se creó con la siguiente línea:
    * **./hola**

<img src="https://user-images.githubusercontent.com/111763968/218334498-b7baeeff-36de-4d9b-a935-c9a4d9bf4038.png" width="1000"><br>



