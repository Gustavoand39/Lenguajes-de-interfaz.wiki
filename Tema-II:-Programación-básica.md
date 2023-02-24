# 2.1 Ensamblador (y ligador) a utilizar

El lenguaje ensamblador es un lenguaje de programación de bajo nivel que se utiliza para escribir programas que interactúan directamente con el hardware de una computadora. Es importante tener en cuenta que cada procesador tiene su propio conjunto de instrucciones, por lo que el ensamblador utilizado debe ser específico para el procesador en el que se está trabajando. Algunos ejemplos de ensambladores populares son: NASM, FASM y GAS (GNU Assembler).

### NASM
NASM (Netwide Assembler) es un ensamblador libre y multiplataforma para la arquitectura x86, capaz de generar código ensamblador para diversas plataformas tanto antiguas como modernas.

NASM utiliza la sintaxis de Intel para el lenguaje ensamblador x86. Además, evita características como la generación automática de sobreescritura (override) de segmentos y la relacionada directiva ASSUME utilizada por el MASM y los ensambladores relacionados con él.
<p align="center">
  <img src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/48/Netwide_Assembler.svg/800px-Netwide_Assembler.svg.png" width="650">
</p>

# 2.2 Ciclos numéricos

Como en cualquier otro lenguaje de programación, hay ocasiones en las que es necesario hacer que el programa no siga una secuencia lineal, sino que repita varias veces una misma instrucción o bloque de instrucciones antes de continuar con el resto del programa, es para esto que se utilizan los **ciclos**.
Existen varios tipos de ciclos predefinidos en ensamblador, aunque también se pueden crear ciclos personalizados por medio de instrucciones de salto.

Algunos ejemplos son los siguientes:

1. **LOOP** <br>
Este ciclo decrementa el valor del registro contador CX, si el valor contenido en CX es cero, ejecuta la siguiente instrucción. En caso contrario, transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

    Un ejemplo sencillo de cómo se puede utilizar el ciclo loop en ensamblador sería para imprimir los números del 1 al 10. El siguiente código utiliza 
    el registro CX para contar el número de iteraciones, y el ciclo loop se encarga de repetir las instrucciones dentro del bucle hasta que CX llegue a 
    cero:
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220797592-661ab9c2-3a8b-4604-b929-f80eb4cd690f.png" width="650">
</p>

2. **LOOPE** <br>
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.

    En este ejemplo, el programa utiliza la instrucción LOOPE para recorrer el arreglo "números" y sumar sus elementos:
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220800309-8380047e-416e-4fd7-aa39-b7ced6689714.png" width="650">
</p>

3. **LOOPNE:** <br>
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loope.

    En este ejemplo, el programa utiliza la instrucción LOOPNE para buscar el primer valor cero en el arreglo "arreglo".
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220801278-2712e8af-5037-4a76-acce-cd3aca70e660.png" width="650">
</p>

4. **LOOPZ:** <br>
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de uno ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo:

    En este ejemplo, el programa utiliza la instrucción LOOPZ para contar el número de caracteres que coinciden en dos cadenas:
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220802594-3ccd8c69-34aa-4294-b129-24d833e65d6e.png" width="650">
</p>

5. **LOOPNZ:** <br>
Esta función decrementa el valor del registro contador CX, si el valor contenido en CX es cero y ZF es diferente de cero ejecuta la siguiente instrucción, en caso contrario transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo, esta es la operación contraria a loopz.

    En este ejemplo, el programa incrementa el valor del registro BX en 1 en cada iteración del ciclo:
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220802360-2a3f1b67-ece1-4668-bd93-8a05c891c9e7.png" width="650">
</p>

📝 **Nota:** Es importante tener en cuenta que la implementación de ciclos numéricos puede variar dependiendo del lenguaje de ensamblador utilizado. La documentación del lenguaje específico debería proporcionar información detallada sobre cómo implementar estos ciclos.

# 2.3 Captura básica de cadenas
Dentro del lenguaje ensamblador no existe el tipo de dato cadena (**string** en otros lenguajes), por lo que para utilizarla es necesario tratar a las cadenas como un conjunto de caracteres reservados bajo el nombre de una sola variable.

El lenguaje ensamblador cuenta con instrucciones que por su naturaleza sirven para el manejo de cadenas, estas son:
* **MOVSB:** Mueve un byte desde una localidad de memoria hasta otra.
* **MOVSW:** Mueve una palabra desde una localidad de memoria hasta otra.
* **LODSB:** Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.
* **LODSW:** Carga en el registro acumulador (AX) el valor de la localidad de memoria determinada por DS:SI.

# 2.4 Comparación y prueba
La comparación y prueba son instrucciones especiales con las que cuenta el microprocesador, estas son **CMP** y **TEST** respectivamente.

### Comparación (CMP)
Esta instrucción compara los dos valores que se le den como parámetros y modifica las banderas de signo (SF), de cero (ZF) y de acarreo (CF) según sea necesario.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220803901-ae003523-e8d0-48a2-8009-6ef2fd741e51.png" width="650">
</p>

### Prueba (TEST)
Verifica que los valores que se le introduzcan como parámetros sean iguales realizando la operación lógica AND, no almacena ningún resultado, pero modifica banderas según sea necesario.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/220804192-e42a489d-1c47-42c9-8bc3-cd71ac63357a.png" width="650">
</p>

# 2.5 Saltos
Los saltos son instrucciones que permiten al programador cambiar el orden de ejecución del programa según sea necesario, dentro de ensamblador existen dos tipos de salto principales: **condicionales** e **incondicionales**.

### Saltos incondicionales
Los saltos incondicionales se utilizan mediante la instrucción JMP, la cual transfiere el control a la línea especificada después de la palabra JMP, la cual puede ser un valor directo o una etiqueta.

También se puede contar como un salto incondicional la instrucción CALL, la cual llama un procedimiento y al terminarla devuelve el control a la línea siguiente de donde se inició la llamada a procedimiento.

### Saltos condicionales
Los saltos condicionales transfieren el control del programa a la ubicación que se les dé como parámetro si al hacer una comparación se cumple la condición establecida en el salto.

Los saltos condicionales son los siguientes:
* **Jump if Above (JA):** Salta cuando el valor es superior, su condición es equivalente al salto JNBE (Jump if Not Below or Equal).
* **Jump if Above or Equal (JAE):** Salta cuando el valor es superior o igual.
* **Jump if Below (JB):** Salta cuando el valor es menor.
* **Jump if Below or Equal (JBE):** Salta cuando el valor es menor o igual.
* **Jump if Equal (JE):** Salta cuando el valor es igual.
* **Jump if Zero (JZ):** Salta cuando el valor es igual.
* **Jump if Not Equal (JNE):** Salta cuando el valor no es igual.
* **Jump if Not Zero (JNZ):** Salta cuando el valor no es cero.
* **Jump if Greater (JG):** Salta cuando el valor es mayor.
* **Jump if Grater or Equal (JGE):** Salta cuando el valor es mayor o igual.
* **Jump if Less (JL):** Salta cuando el valor es menor.
* **Jump if Less or Equal (JLE):** Salta cuando el valor es menor o igual