### Resumen
Se trata de un programa que permite al usuario ingresar una serie de números y luego muestra la suma total de esos números. El programa utiliza interrupciones del sistema operativo para mostrar mensajes en pantalla, leer la entrada del usuario y realizar operaciones aritméticas para calcular la suma. Además, incluye funciones para convertir la suma en una cadena de caracteres y mostrarla al usuario.

### Objetivo
Resolver la problematica planteada.

### Introducción
El proyecto trata de resolver la problematica de crear un programa que permita al usuario ingresar una serie de números hasta que el usuario lo desee, cuando termine de ingresar los números, el programa deberá realizar la suma de todos esos números ingresados y mostrar el resultado en la consola.

### Metodología
<br>

**Código**
```
section .data
    msg db "Ingrese un numero (Ingrese un cero para terminar): "
    ln_msg equ $-msg

    total db "La suma total es: ", 0
    ln_total equ $-total

section .bss
    num resb 2
    suma resb 3
    str_suma resb 3

section .text
    global _start

_start:
    ; Mostrar mensaje para ingresar el número
    mov eax, 4
    mov ebx, 1
    mov ecx, msg
    mov edx, ln_msg
    int 0x80

    ; Leer el número ingresado
    mov eax, 3
    mov ebx, 0
    mov ecx, num
    mov edx, 2
    int 0x80

    ; Convertir el número ingresado a entero
    xor eax, eax ; Estable el registro eax en cero
    mov al, [num] ; Mover el valor ingresado a al
    sub al, 48 ; Restar el valor ASCII de '0' para obtener el número

    ; Sumar el número al acumulador
    add dword [suma], eax ; dword es para indicar que se suman 4 bytes

    cmp al, 0 ; Comparar con el valor cero
    je terminar ; Salir si se ingresa un cero

    jmp _start ; Volver a leer el siguiente número

    terminar:
        ; Mostrar el mensaje de la suma total
        mov eax, 4
        mov ebx, 1
        mov ecx, total
        mov edx, ln_total
        int 0x80

        ; Convertir la suma a una cadena y almacenarla en str_suma
        xor ecx, ecx ; Establecer ecx en cero (contador de longitud de cadena resultante)
        mov eax, [suma] ; Mover la suma a eax
        mov ebx, 10 ; base decimal

        convertir:
            xor edx, edx ; limpiar edx antes de dividir
            div ebx ; dividir eax entre ebx y almacenar el residuo en edx
            add dl, '0' ; sumar el valor ASCII de 0 para obtener el dígito
            push dx ; almacenar dl en la pila (se usa dx porque push solo funciona con registros de 16 o 32 bits)
            inc ecx ; incrementar el contador de longitud de cadena resultante

            cmp eax, 0 ; comparar eax con cero para ver si hay más dígitos por convertir
            jne convertir ; si aún hay más dígitos por convertir, volver a ejecutar convertir

        copiar_cadena:
            pop dx ; recuperar el siguiente dígito desde la pila
            mov [str_suma + ecx - 1], dl ; almacenar dl en str_suma en orden inverso (para obtener los dígitos en orden correcto)
            dec ecx ; decrementar el contador de longitud de cadena resultante

            cmp ecx, 0 ; comparar ecx con cero para ver si ya se copiaron todos los dígitos a str_suma
            jne copiar_cadena ; si aún hay más dígitos por copiar a str_suma, volver a ejecutar copiar_cadena

    ; Mostrar el valor de la suma (str_suma)
    mov eax, 4
    mov ebx, 1
    lea ecx,[str_suma] ; lea carga la dirección de memoria de str_suma en ecx
    mov edx,[suma]
    int 0x80

mov eax,1 
mov ebx,0 
int 0x80 
```

* .data y .bss son secciones donde se declaran variables y datos estáticos.

* En la sección .data, se definen las cadenas de mensajes que se mostrarán en pantalla. msg es el mensaje para solicitar al usuario que ingrese un número, y total es el mensaje que mostrará la suma total.

* ln_msg y ln_total son etiquetas que se usan para calcular la longitud de las cadenas de mensajes.

* En la sección .bss, se reservan espacios en memoria para las variables num, suma y str_suma. Estas variables se usarán para almacenar el número ingresado, la suma acumulada y la suma convertida a cadena, respectivamente.

* En la sección .text se encuentra el código principal del programa.

* _start es la etiqueta donde comienza la ejecución del programa.

* Las siguientes instrucciones utilizan la llamada al sistema write (interrupción 0x80) para mostrar el mensaje msg en pantalla.

* Luego, se utiliza la llamada al sistema read (interrupción 0x80) para leer el número ingresado por el usuario y almacenarlo en num.

* Después se realiza la conversión del número ingresado a entero. Se utiliza la instrucción xor para establecer el registro eax en cero y luego se realiza una serie de operaciones aritméticas para convertir el número ASCII a su equivalente en valor numérico.

* A continuación, se suma el número ingresado al acumulador suma utilizando la instrucción add. La instrucción dword se utiliza para indicar que se están sumando 4 bytes.

* Se compara el valor ingresado con cero utilizando cmp. Si el valor es cero, se salta a la etiqueta terminar y se muestra el mensaje total utilizando la llamada al sistema write.

* A continuación, se realiza la conversión de la suma total a una cadena de caracteres utilizando un algoritmo de división y resto. Se utiliza la instrucción div para dividir la suma (eax) por 10 y obtener el dígito menos significativo. Luego, se suma el valor ASCII de '0' al resto obtenido para obtener el dígito correspondiente y se almacena en la pila. Esto se repite hasta que la suma se convierta completamente en dígitos individuales.

* Después de obtener los dígitos en la pila, se copian en orden inverso en str_suma para que los dígitos estén en el orden correcto. Esto se hace mediante la instrucción pop para extraer los dígitos de la pila y luego se almacenan en str_suma utilizando un contador ecx.

* Finalmente, se muestra en pantalla la cadena str_suma utilizando la llamada al sistema write.

* Las últimas instrucciones (mov eax, 1, mov ebx, 0, int 0x80) se utilizan para finalizar el programa y salir. Estas instrucciones hacen una llamada al sistema para salir del programa.

### Resultados
<p align="center">
  <img src="https://github.com/Gustavoand39/Lenguajes-de-interfaz/assets/111763968/878f833f-1411-42b0-93e0-c15b4331dfd8">
</p>

### Análisis
El resultado no fue el esperado en su totalidad, pero se logró obtener un resultado mínimo que permite resolver parte de la problematica planteada.

### Conclusiones
El desarrollo de este proyecto ha demostrado la aplicación y consolidación de los conocimientos adquiridos en la materia de lenguajes de interfaz. A través de la implementación del código en lenguaje ensamblador x86, se ha puesto en práctica la comprensión de los conceptos fundamentales de este lenguaje, incluyendo la manipulación de variables, las operaciones aritméticas y las interacciones con el sistema operativo mediante interrupciones.

Este proyecto ha sido una valiosa oportunidad para aplicar y fortalecer los conocimientos adquiridos en la materia de lenguajes de interfaz, proporcionando una experiencia práctica en el desarrollo de programas en lenguaje ensamblador y afianzando las habilidades necesarias para trabajar con este tipo de lenguajes de programación.

### Referencias
* N/A