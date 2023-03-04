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

# 2.6 Ciclos condicionales
Dentro de la programación existen ocasiones en la que es necesario ejecutar una misma instrucción un cierto número de veces, el cual no siempre es conocido por el programador o puede cambiar durante la ejecución del programa, para lo que existen los ciclos condicionales, los cuales una vez se cumpla la condición que tienen establecida, dejaran de ejecutarse como ciclo y permitirán que el programa continúe con su flujo normal.

En ensamblador no existen de forma predefinida estos ciclos, pero pueden crearse haciendo uso de los saltos incondicionales, generando ciclos que se repetirán hasta que se cumpla la condición definida por el programador. El programador es responsable de crear la lógica para verificar la condición de ciclo y definir cuándo se debe salir del ciclo.

**Por ejemplo:**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221428933-e70c650d-d6ee-4635-91f4-55c90988bc89.png" width="800">
</p>

# 2.7 Incremento y decremento
En ensamblador existen dos instrucciones que cumplen con el propósito de aumentar o reducir el valor contenido dentro de un registro.

### INC
Incrementa en uno el valor contenido dentro del registro que se le dé como parámetro.

### DEC
Reduce en uno el valor contenido dentro del registro que se le dé como parámetro.

**Por ejemplo:**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221429176-1f9fdfda-b0ee-498e-bd2c-ede39dbe4a27.png" width="800">
</p>

En este código:
* Primero se carga el valor 5 en el registro AX.
* Luego, se utiliza la instrucción DEC para restar 1 al valor de AX.
* Y luego INC para sumar 1 al valor de AX.

También se muestra cómo usar DEC e INC para decrementar y aumentar el valor de una memoria apuntada por el registro BX.
* Primero, se carga el valor 10 en BX. 
* Luego se utiliza DEC para restar 1 al valor de memoria apuntado por BX.
* Después, se utiliza INC para sumar 1 al valor de memoria apuntado por BX.

Nótese que, en ambos casos, se utiliza WORD PTR para indicar que se está trabajando con un dato de 16 bits.

# 2.8 Captura de cadenas con formato
El capturar cadenas con formato permite el movimiento, comparación o búsqueda rápida entre bloques de datos, las instrucciones son las siguientes:

### MOVC
Esta instrucción permite transferir un carácter de una cadena.

### MOVW
Esta instrucción permite transferir una palabra de una cadena.

### CMPC
Este comando es utilizado para comparar un carácter de una cadena.

### CMPW
Esta instrucción es utilizada para comparar una palabra de una cadena.

### SCAC
Esta instrucción permite buscar un carácter de una cadena.

### SCAW
Esta instrucción se utiliza para buscar una palabra de una cadena.

### LODC
Esta instrucción permite cargar un carácter de una cadena.

### LODW
Esta instrucción es utilizada para cargar una palabra de una cadena.

### STOC
Esta instrucción permite guardar un carácter de una cadena.

### STOW
Esta instrucción es utilizada para guardar una palabra de una cadena.

# 2.9 Instrucciones aritméticas
Dentro de ensamblador se pueden llevar a cabo las 4 instrucciones aritméticas básicas, cada una de ellas cuenta con su propia función:

### Instrucción de Suma ADD
Suma los operandos que se le dan y guarda el resultado en el primer operando.

**Ejemplo:**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221429802-f0305aee-39b6-43f5-9c7f-eb1d834b09be.png" width="700">
</p>

### Instrucción de Resta SUB
Resta el primer operando al segundo y almacena el resultado en el primero.

**Ejemplo:**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221429842-8f134132-aa47-4966-99d6-5cd6774c933c.png" width="700">
</p>

### Instrucción de multiplicación MUL
Multiplica el contenido del acumulador por el operando, a diferencia de los métodos anteriores, solo es necesario indicar el valor por el que se multiplicará, ya que el resultado siempre es almacenado en el registro AX.

**Ejemplo:**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221429911-4f5120e2-a8f6-4a57-9e24-2477c2e0e1f1.png" width="700">
</p>

### Instrucción de división DIV:
Divide un numero contenido en el acumulador entre el operando fuente, el cociente se guarda en AL o AX y el resto en AH o DX según el operando sea byte o palabra respectivamente. Es necesario que DX o AH sean cero antes de la operación por lo que es necesario utilizar el ajuste de división antes del la instrucción DIV.

**Ejemplo:**
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221429955-6da8ec14-ad27-4350-9a92-56f03fecaae1.png" width="700">
</p>


Otras instrucciones podrían ser:

```
NEG: Esta instrucción permite cambiar el signo de un valor almacenado en un registro. Por ejemplo, "NEG BX" cambiará el signo del valor almacenado en el registro BX.

AND, OR, XOR: Estas instrucciones permiten realizar operaciones lógicas sobre los valores almacenados en dos registros. "AND AX, BX" realizará una operación lógica "and" entre los valores almacenados en los registros AX y BX, y almacenará el resultado en el registro AX.
```

# 2.10 Manipulación de la pila
La pila es un grupo de localidades de memoria que se reservan para contar con un espacio de almacenamiento temporal cuando el programa se está ejecutando.

La pila es una estructura de datos del tipo LIFO (Last In First Out), esto quiere decir que el último dato que es introducido en ella, es el primero que saldrá al sacar datos de la pila.

Para la manipulación de la pila ensamblador cuenta con dos instrucciones específicas, las cuales son las siguientes:

### Push
Esta instrucción permite almacenar el contenido del operando dentro de la última posición de la pila.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221430660-6304d88d-1061-47f0-bead-7a6357764e49.png" width="700">
</p>

### Pop
Esta instrucción toma el último dato almacenado en la pila y lo carga al operando.
<p align="center">
  <img src="https://user-images.githubusercontent.com/111763968/221430627-5564dbe8-a5a6-43bb-a0db-3454b68cd6cc.png" width="700">
</p>


Otras instrucciones que se utilizan en la manipulación de la pila incluyen:

```
MOV ESP, EBP: mueve el puntero de la pila (ESP) al valor del registro EBP, lo que se utiliza a menudo al final de una función para deshacer los cambios realizados en la pila durante la función.

ADD ESP, x: aumenta el puntero de la pila en un valor específico x, utilizado para liberar espacio en la pila después de una llamada de función o una asignación de memoria.

SUB ESP, x: disminuye el puntero de la pila en un valor específico x, utilizado para reservar espacio en la pila para variables locales o registros temporales.

LEA EAX, [ESP+x]: carga la dirección de memoria de un valor en la pila en el registro EAX, utilizado para acceder a los parámetros pasados a una función a través de la pila.
```

# 2.11 Obtención de cadena con representación decimal
# 2.12 Instrucciones lógicas
# 2.13 Desplazamiento y rotación
# 2.14 Obtención de una cadena con la representación hexadecimal
# 2.15 Captura y almacenamiento de datos numéricos
# 2.16 Operaciones básicas sobre archivos de disco