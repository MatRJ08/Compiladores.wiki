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

Son más rápidos que los no determinístico

**Autómatas de estados finitos NO determinístico**

No se puede determinar con "exactitud" el camino dentro del autómata
- Hay un varios caminos para un lenguaje en particular (es decir para una entrada _**puede**_ haber varios caminos)

Hay movimientos epsilon

Generalmente son más pequeños (porque pueden optimizar o compactar algunos pasos)