# Práctica No. 1 - Operación lógica AND

### Resumen
El programa en lenguaje ensamblador proporcionado tiene como objetivo principal imprimir texto en la salida estándar, aplicando formatos y colores específicos en la terminal. Utiliza una macro llamada "imprime" para configurar los registros necesarios y realizar las llamadas al sistema correspondientes a fin de imprimir el texto en pantalla. Además, se definen datos estáticos, como cadenas de texto y códigos de control de escape, que se utilizan para personalizar la apariencia del texto impreso. 

### Objetivo
Realizar impresiones en la salida estándar, aplicando formatos y colores específicos en la terminal.

### Introducción
El programa proporcionado se enfoca en imprimir texto en la salida estándar de manera personalizada, aprovechando los códigos de control de escape para aplicar formatos y colores específicos en la terminal. A través de una combinación de instrucciones y macros, el programa configura los registros necesarios y realiza llamadas al sistema para lograr el efecto deseado. 

### Metodología
<br>

**Código**
<p align="center">
  <img src="https://github.com/Gustavoand39/Lenguajes-de-interfaz/assets/111763968/2afdcd08-d7a6-4e1b-922c-4ff1367dd66a">
</p>

<br>

**Definición de una macro:**

```
%macro imprime 2
    mov eax, 4
    mov ebx, 1
    mov ecx, %1
    mov edx, %2
    int 0x80
%endmacro
```

En esta sección, se define una macro llamada "imprime" que toma dos argumentos. Esta macro se utiliza para imprimir una cadena de texto en la salida estándar. Los valores de los argumentos se utilizan para configurar los registros necesarios para llamar a la interrupción del sistema "int 0x80" y realizar la llamada al sistema para imprimir el texto.

<br>

**Definición de secciones de datos:**

```
section .data
    texto db "----------texto----------"
    lontexto equ $-texto

    codigo db 0x1b, "[33;46m",0x1b,"[2j",0x1b,"[5;20f"
    loncodigo equ $-codigo

    codigo2 db 0x1b, "[33;46m"
    loncodigo2 equ $-codigo2
```

En esta sección, se definen diferentes datos estáticos utilizados en el programa. Estos datos incluyen cadenas de texto y códigos de control de escape utilizados para cambiar el formato y el color de la salida en la terminal.
* La cadena de texto "texto" contiene el texto que se imprimirá.
* La variable "lontexto" se utiliza para calcular la longitud de la cadena "texto".
* "codigo" y "codigo2" son códigos de control de escape utilizados para cambiar el formato y el color de la salida en la terminal.
* "loncodigo" y "loncodigo2" se utilizan para calcular la longitud de los códigos de control de escape.

<br>

**Definición de la sección de texto y punto de entrada:**

```
section .text
    global _start

_start:
```

En esta sección, se define la sección de texto y se establece el punto de entrada del programa en la etiqueta "_start".

<br>

**Llamadas a la macro "imprime":**

```
imprime codigo, loncodigo
imprime texto, lontexto
imprime codigo2, loncodigo2
imprime texto, lontexto
```

Estas líneas llaman a la macro "imprime" con diferentes argumentos para imprimir el código de control de escape, el texto y los códigos de control de escape nuevamente.

<br>

**Terminación del programa:**

```
mov eax, 1
mov ebx, 0
int 0x80
```

Estas instrucciones configuran los registros para realizar una llamada al sistema que termina el programa. La interrupción "int 0x80" con los valores adecuados en los registros causa la finalización del programa.

### Resultados
<p align="center">
  <img src="https://github.com/Gustavoand39/Lenguajes-de-interfaz/assets/111763968/1c81eb2d-2d39-49dd-9973-c4c9708725fe">
</p>

### Análisis
El programa imprime texto con formatos y colores personalizados, creando una presentación visualmente atractiva en la terminal de manera correcta.

### Conclusiones
En conclusión, el programa presentado demuestra la capacidad de personalización y control que se puede lograr al imprimir texto en la terminal utilizando códigos de control de escape. Mediante el uso de macros y llamadas al sistema, el programa permite cambiar el formato y el color del texto impreso, brindando una experiencia visualmente atractiva. Este enfoque directo en la programación de bajo nivel ofrece un nivel de precisión y flexibilidad que puede resultar útil en una variedad de aplicaciones, como interfaces de usuario basadas en la terminal, presentaciones gráficas y aplicaciones de visualización de datos.

### Referencias
* N/A