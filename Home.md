¿Qué es una wiki?

Una wiki en github es la parte de un proyecto de github donde se encuentra toda la documentación del proyecto.

¿Para qué suele usarse?

Suele usarse para informar el uso correcto del proyecto, los cambios que puede ir sufriendo, etc.

Explique con sus propias palabras cuál es la diferencia entre memoria dinámica y estática.

Memoria estática: es una parte de memoria reservada para una variable la cual no puede ser modificada durante el tiempo de ejecución.
Memoria dinámica: es una parte de memoria reservada para una variable, esta puede ser modificada durante el tiempo de ejecución.

¿Cuáles son las características de cada una?

Dinámica:

Utiliza una parte de la memoria principal denominada heap.
Apoya el uso eficiente de la memoria durante la ejecución.
Requiere de punteros que almacenen direcciones de memoria real.
Cada vez que se este reservando memoria esta debe ser liberada antes de salir del programa.

Estática:

Se define explícitamente al declarar una variable, ya sea global o local.
El compilador genera automáticamente el espacio de memoria.
Se mantiene fija durante toda la vida de la variable.

¿En qué casos se debe usar cada una?

Se usa memoria estática cuando se tiene información sobre el tamaño de la variable a crear.
Se usa memoria dinámica cuando no se tiene información sobre el tamaño de la variable a crear.
