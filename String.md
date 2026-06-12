
Un String es dinamico pero por defecto cuando es inmutable se guarda en Stack, para crearlo se usa
```rust
let papu: String::from("Hola Mundo");
```
Este, contrario de `&str`, se puede colocar mutable
```rust
let mut papu2: String::from("Hola Luna");
```

Cuando se agrega que `papu2` sea mutable tenemos que recordar que las regiones[[Stack y Heap] ] se diferencian en conocer si el size de esa estructura es dinamica, en este caso como el String puede cambiar ya que es **mutable** entonces este mismo se encontrara en el Heap
