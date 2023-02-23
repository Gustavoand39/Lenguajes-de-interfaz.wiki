# 2.1 Ensamblador (y ligador) a utilizar

### NASM
NASM (Netwide Assembler) es un ensamblador libre y multiplataforma para la arquitectura x86, capaz de generar código ensamblador para diversas plataformas tanto antiguas como modernas.

NASM utiliza la sintaxis de Intel para el lenguaje ensamblador x86. Además, evita características como la generación automática de sobreescritura (override) de segmentos y la relacionada directiva ASSUME utilizada por el MASM y los ensambladores relacionados con él.

# 2.2 Ciclos numéricos

Como en cualquier otro lenguaje de programación, hay ocasiones en las que es necesario hacer que el programa no siga una secuencia lineal, sino que repita varias veces una misma instrucción o bloque de instrucciones antes de continuar con el resto del programa, es para esto que se utilizan los **ciclos**.
Existen varios tipos de ciclos predefinidos en ensamblador, aunque también se pueden crear ciclos personalizados por medio de instrucciones de salto.

Algunos ejemplos son los siguientes:

1. **LOOP** <br>
Este ciclo decrementa el valor del registro contador CX, si el valor contenido en CX es cero, ejecuta la siguiente instrucción. En caso contrario, transfiere el control a la ubicación definida por la etiqueta utilizada al momento de declarar el ciclo.
<img src=https://user-images.githubusercontent.com/111763968/220796659-db543b87-ac06-4bb8-92a0-c635e8b0c159.png">

2. **FOR** <br>
Este ciclo consiste en inicializar el registro contador con un valor inicial, luego se realiza una comparación para determinar si se cumple la condición de término. En cada iteración del ciclo, se ejecutan las instrucciones contenidas en el cuerpo del ciclo y se incrementa el valor del registro contador. Si la condición de término no se cumple, el programa salta de nuevo al inicio del ciclo para repetir el proceso.
3. **WHILE** <br>
Este ciclo comprueba la condición de término antes de ejecutar el cuerpo del ciclo. Si la condición se cumple, se ejecutan las instrucciones contenidas en el cuerpo del ciclo y el programa salta de nuevo al inicio del ciclo. Si la condición no se cumple, el ciclo se detiene y el programa continúa con la instrucción que sigue al cuerpo del ciclo.
4. **REPEAT/UNTIL** <br>
En este ciclo, se ejecutan las instrucciones contenidas en el cuerpo del ciclo al menos una vez, luego se comprueba una condición de término. Si la condición no se cumple, el ciclo vuelve a ejecutarse hasta que se cumpla la condición de término.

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

### Prueba (TEST)
Verifica que los valores que se le introduzcan como parámetros sean iguales realizando la operación lógica AND, no almacena ningún resultado, pero modifica banderas según sea necesario.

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