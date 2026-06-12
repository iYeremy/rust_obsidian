Son tipos de datos que contienen datos en su interior

La tupla es inmutable y puede almacenar diferentes tipos de datos
```
let tupla: (u16, f32, bool) = (12, 15.325, 0);
```

También están los arrays, son inmutables por default, contienen el mismo tipo de dato y tiene un size fijo. Se declara con `[Tipo; size]`
```
let array: [i8, 4] = [1, 2, 3, 4]

// para acceder a un elemento se usa arr[i]
let var0: i8 = arr[0];

```

> si podemos acceder a un elemento y queremos hacerlo de forma CICLICA pues como todo lenguaje de programacion tiene los tipos de [[Ciclos]] de iteracion