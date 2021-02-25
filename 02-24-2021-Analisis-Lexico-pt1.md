## Análisis Léxico

recibe un código fuente

insumo que se recibe y se desea compilar

**Leer y reconocer lo que tiene el código fuente**
1. identificar c/u de los elementos atómicos
1. clasifica los elementos atómicos

**Token o componente lexico**

Cadena de caracteres que posee un significado coherente en un lenguaje
- Ej: if
   - Tiene sentido porque cumple ciertas reglas

**Lexema**

Secuencia de caracteres en un programa fuente que tiene correspondencia con el patrón para un token determinado.
- Ej: else

**Alfabeto**

Conjunto finito de símbolos {a,b,c}
- Lo que se utiliza para los tokens y lexemas

**Hilera vacía**

Representada por "un 3 al revés (epsilón)", es una hilera especial de tamaño 0
- ""

**Lenguaje**

Conjunto de hileras, generado en base a un alfabeto
-Ej: del alfabeto {a,b,c}
   - abb
   - abc
   - bcc

**Hilera**

secuencia de caracteres finitos generado a base de un alfabeto

**Clase de token**

 - En el lenguaje Natural
   - Sustantivos verbos, adjetivos, etc.
- En progra
   - Identificadores, palabras reservadas, operadores, identificadores, etc.

Las clases de token están previamente definidos, al compilar se clasifican los tokens y lexemas dentro de estas clases 

Debe existir un conjunto de clases

Ademas todas las clases deben poseer un conjunto de reglas


- Identificadores
- Enteros
- Palabras reservadas
- Espacio en blanco

`La salida del análisis léxico esta compuesto por el token/lexema y la clase de token`

Tareas fundamentales del análisis léxico

1. identificar c/u de los tokens
1. clasifica los elementos lexemas en su `token class`

`Los compiladores normalmente poseen un look ahead, para saber si su hipótesis de los tokens asignados a un token class es correcto.`
- `Depende del lenguaje que tanto ve adelante, normalmente busca identificadores para dar la hipótesis como correcta`
- `Normalmente busca patrones (**expresiones regulares**)`

**Expresiones regulares**

Manera de generar un patrón con **reglas necesarias** para identificar elementos con ciertas características

Existen dos expresiones regulares básicas

- String simple
- Epsilón

Existen tres expresiones regulares compuestas

- Unión (es un or)
   - A + B = {a | a pertenece a A} U b | b pertenece a B}
   - A | B

- Concatenación (and)
   - AB { ab | a pertenece a A y b pertenece a B}

- Iteración o clausula de cleene
   - Ej: A* = una potencia (de enteros positivos) de concatenaciones a si mismo. Al ser elevado a cero da epsilón

`Los paréntesis son símbolos de agrupación`

