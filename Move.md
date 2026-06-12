Al asignar un valor a otra variable (ej. `let y = x;`), la propiedad se traslada. La variable original (`x`) ya no es válida, lo que evita que dos variables intenten limpiar la misma memoria cuando finaliza el programa. 

En el caso de un [[String]] seria:
```rust
let x: String = String::from("hola papus");
let y: String = x;

printlnt!("{}", x); // va a dar error
```

En la primera linea se quiso tener x como el String principal que apunta a la cadena de texto "Hola papus". Tiene una capacidad de 10, esta capacidad se pueden interpretar como cajitas vacias. Despues tiene longitud 10, es decir que de las 10 cajitas de capacidad disponibles, todas estan siendo ocupadas por un char.
![[Drawing 2026-06-12 17.11.37.excalidraw.png]]
Ahora que y toma el valor de x, y apunta a la cadena String, Rust decide que como ahora "y" contiene la cadena de String, a x no le queda nada entonces decide borrarlo. Por eso al intentar imprimir x el programa no copila

![[Drawing 2026-06-12 17.24.28.excalidraw.png]]

>[!TAP] Si se desea que tanto x como y esten vivos y tengan la cadena de String, se le agrega la funcion .clone a x, es decir y = x.clone() asi se duplicala cadena de String que esta en el Heap y ahora tendremos dos, x apuntara a la original, y a la copia de la original