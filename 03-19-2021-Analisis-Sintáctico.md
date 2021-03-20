**Parsin**

Toma la secuencia de tokens como entrada

Produce un árbol de parseo (AST)

Ej

ENTRADA:   If x = y then 1 else 2 fi

Entrada del parser: if ID = ID THEN INT ELSE INT FI

Salida el arbol: en el video se muestra como queda

**Gramáticas libres de contexto**

No todas las hileras de tokens son programas válidos

Debe de distinguir entre hileras validas y las no validas. Y generar los tipos de errores

Se escribe un lenguaje para describir las hileras validas. Además algún método para determinar los no validos

Los lenguajes de programación poseen estructuras recursiva

Las gramáticas libres de contexto son una notación natural para este tipo de estructura recursiva


Consiste en:
* Un conjunto de terminales T (partes atómicas, es decir, números, letras, identificadores, operadores)
* Un conjunto de No terminales N (Facilita generar recursividad)
   * Elemento usado para realizar reemplazos y finalmente generar un terminal un terminal o una hilera vacía
* Un símbolo de inicio S
* Un conjunto de producciones P
   * Elemento compuesto por terminales y/o no terminales

Ej: Para una gramática compuesta por paréntesis

S->(S)
* 2 terminales {"(",")"}
* Un no terminal "S"

S-> epsilón


[No terminales] -> [producciones]

Las producciones pueden ser leídas como un tipo de reglas

Los terminales deben ser tokens del lenguaje

* Una derivación es una secuencia de producciones
* Una derivacion puede ser dibujada como un arból
   * La raiz es el símbolo inical
   * Las hojas son terminales
 
