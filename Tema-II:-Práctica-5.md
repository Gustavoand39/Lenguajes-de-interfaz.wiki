# Práctica No. 5 - Multiplicación

### Resumen
En este trabajo se realiza la multiplicación entre dos números, obteniendo así su resultado en consola. Es un programa similar a las prácticas pasadas, solo que, en esta ocasión, cambiando la operación.

### Objetivo
Comprender como obtener el resultado entre dos números que son multiplicados, así como, saber un poco el funcionamiento de la palabra '**mul**' y sus características.

### Introducción


### Metodología

**Código**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220955640-1d658348-fc52-4870-b03c-4b692df4c23c.png" width="700">
</p>

El código realiza una serie de operaciones matemáticas y luego imprime el resultado en consola. A continuación, se explicará el código línea por línea:

* La primera línea define la sección de datos llamada '**.bss**' y se declara una variable llamada 'resultado' que se trata de un byte reservado (resb) para contener un solo valor.
* La siguiente línea define una sección de código llamada '**.text**' y declara que la función "**_start**" sea global, esto indica que es la función de inicio del programa.
* Dentro de las siguientes líneas de código se realiza la multiplicación de dos números. Primero, se mueve el número 3 al registro AX y luego se mueve el número 3 al registro CS. En seguida, se multiplica el contenido de AX y CX, lo que produce el resultado de 9, este será almacenado en los registros DX y AX.
* Se agrega el número 48 al contenido de 48, al agregar este número al resultado hará que el resultado de la multiplicación sea convertido a su representación en ASCII.
* Ahora se mueve el contenido de AX a la variable "resultado" definida en un inicio.
* Ahora llamaremos la función del sistema de escritura 'write' con las siguientes líneas:
    * **EAX = 4:** Código de llamada del sistema para la función 'write'.
    * **EBX = 1:** Descriptor de archivo para la salida estándar.
    * **ECX:** La dirección de la palabra resultado.
    * Finalmente realiza una interrupción para salir.
* Después de imprimir el resultado, se realiza una llamada del sistema para 'exit' y poder salir del programa.

### Resultados

### Análisis

### Conclusiones

### Referencias