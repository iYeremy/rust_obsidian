Todo los lenguajes de programacion necesitan gestionar su memoria de alguna manera, ya sea borrar porque las variables ya no se usan o mantener ya que estan en uso. Hay varias tecnicas para gestionar memoria, una de estas es el recolector de basura este va analizando el codigo en **tiempo de ejecucion** y asi va liberando memoria borrando variables que ya no se usan (lo usan C# y Java). 
Es un sistema que se ejecuta en segundo plano mientras el programa esta activo

Otra estrategia es la que usan C y C++ donde dejan al programador la responsabilidad de gestionar la memoria, propenso a errores humanos

[[Rust]] en cambio tiene algo unico que es el [[Ownership]] donde una variable queda sin uso se desaloja en la memoria, lo hace el copilador de manera automatica en tiempo de copilacion, analiza el codigo y si ve una variable dejo de ser utilizada la quite de la memoria para que en cuando el programa este en ejecucion automaticamente la variable se libere.

Donde se ve la gestion de memoria? En gran escala se encuentra en 2 regiones de la memoria RAM [[Stack y Heap]] 

**En general**
[[Ownership]] responde: ¿Quién es el dueño?

[[Borrowing]] responde: ¿Quién puede usar el dato?

[[Lifetimes]] responde: ¿Durante cuánto tiempo es válido ese préstamo?