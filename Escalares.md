
Hay diversos tipos de escalares, no son muy diferentes a los que ya se usan en C++ o Python

Los enteros se manejar por bits
```
let x: i8 = 1;
```
En este caso se le asigno a la variable x un numero CON signo de 8 bits, es decir de -128 a 127.

Para asignar uno SIN signo se hace como:
```
let y: u8 = 5;
```
En este caso va de 0 a 255.

> Como nota con `isize` y `usize` asume el numero de bits con el de la CPU de la computadora.

Con los floats de manera similar a los enteros pero con la letra f
```
let z: f8 = 1,5
```

> No se pueden sumar diferentes tipos de datos, es decir `u8 + u16` no es valido o `i8 + f32` tampoco lo es

Despues como lo demas esta el tipo de dato `bool` y `char`.
