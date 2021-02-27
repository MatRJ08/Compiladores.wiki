# Volver a ver inicio del video

Máquina abstracta:

- Ej maquina de turing


***

**Fases de un compilador** (_son ordenadas_)

1. **Análisis léxico**
   - Abstraer el código fuente
2. **Parseo o Sintaxis**
   - Verificación de la reglas de sintaxis
3. **Análisis semántico**
   - Determinar si el código tiene sentido
4. **Optimización**
   - Un esfuerzo para hacer el código mejor. Usar los recursos de una manera más optima
5. **Generación de código**
   - Escribir el código

### Análisis léxico
**Reconoce palabras**

`Elementos atómicos = palabras reservadas`

- Encuentra cada uno de los elementos atómicos del fuente
- Clasifica los elementos atómicos
- Encuentra las variables y sus funciones
- Identifica constantes
- Identifica operadores
- Genera una tabla de símbolos con cada identificador y sus atributos


`Al ser el primer paso es el que monta las bases de todo el compilador`


### Análisis sintáctico

**Diagramas**

- Entiende la estructura de la sentencia
   - Valida el cumplimiento de las reglas de sintaxis _(No verifica que tenga sentido, solo que cumpla las reglas)_
- Crea un diagrama(árbol de sentencias o árbol de parseo)
   - Genera el orden de ejecución de las sentencias o bien la procedencia de una sentencias

### Análisis Semántico

**Verifica que el código tenga sentido**
- Ya con la sintaxis verificada busca que no hayan inconsistencias (como asignar un char a un int)
- Busca disminuir la ambigüedad

### Optimización

- Busca que el programa use de manera más eficiente los recursos de la maquina 
- Automáticamente se modifican los programas de tal manera que:
   - Se ejecutan de forma más eficiente y rápida
   - Use menos memoria 
- Todo esto sin modificar el comportamiento original

### Generación de código

- Generalmente en ensamblador
- Traducción a otro lenguaje


