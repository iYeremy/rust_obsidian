
Las variables son inmutable, una vez que asignas un valor a un nombre, este no se puede cambiar más adelante en el programa
```
let x = 2;
// Ahora cambio x=3
x = 3; // Esto va a dar error
```

Toca asignar que sea mutable para cambiar el valor de la variable
```
let mut x = 2;
x = 3;
```

El copilador puede inferir los [[Tipos de datos]] automáticamente, pero se le puede asignar manualmente
```
let mut x: i32 = 4;
```

Se pueden agregar constantes, pero el copilador ya no infiere el tipo de dato
```
const CICLOS: i32 = 5;
```

Otro concepto clave es el [[Shadowing]] para reasignar el valor de una variable INMUTABLE