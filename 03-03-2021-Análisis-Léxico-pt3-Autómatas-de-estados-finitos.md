### Análisis Léxico

**Autómatas de estados finitos**

Componentes de un autómata finito

- Un alfabeto de entrada
- Un conjunto de estados
- Un estado inicial
- Un conjunto de estados de aceptación
- Un conjunto de transiciones
   - Los movimientos para pasar de estado

**Transición**

S1->aS2

Se lee desde el estado S1 pase al estado S2 con el input a

**Notación alternativa**

Un estado: un círculo

El estado inicial: flecha que apunta a un circulo

Un estado de aceptación: dos círculos inscritos

Una transición: una flecha saliendo de un estado, con el input correspondiente (Existe el movimiento epsilon)


`Si hay una transición bidireccional, no se puede representar con una flecha bidireccional, se deben usar dos flechas normales para cada lado`

** Movimiento epsilon**

Hacer una transición sin necesidad de un input (opcional)

`Tambien se puede interpretar como estar en ambos estados`

**Autómatas de estados finitos determinístico**

Se puede determinar con "exactitud" el camino dentro del autómata
- Hay un solo camino para un lenguaje en particular (es decir para una entrada solo hay un camino)

NO hay movimientos epsilon

Puede tener transiciones a si mismo

Son más rápidos que los no determinístico

**Autómatas de estados finitos NO determinístico**

No se puede determinar con "exactitud" el camino dentro del autómata
- Hay un varios caminos para un lenguaje en particular (es decir para una entrada _**puede**_ haber varios caminos)

Hay movimientos epsilon

Generalmente son más pequeños (porque pueden optimizar o compactar algunos pasos)


***
 Proceso del análisis léxico

- Especificación léxica (Conjunto de reglas)
- Expresiones regulares
- Autómatas finitos NO determinístico (NFA)
- Autómatas finitos determinístico (DFA)
- Implemento del DFA

**De NFA a DFA**
- **Cierre de epsilon**

   - Es todos los estados en los que se puede estar sin consumir ningún estado. Esto se define para cada estado (Siempre se debe agregar el mismo estado al conjunto)

- El cierre de epsilon del estado inicial, se toma como el estado inicial del DFA
   - Así consecutivamente con todos los estados

