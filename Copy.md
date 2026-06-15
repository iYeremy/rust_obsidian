Para tipos de datos simples (como números enteros o booleanos) que tienen un tamaño conocido en tiempo de compilación, Rust copia los bits en lugar de transferir la propiedad. Ambas variables pueden coexistir.

si hablaramos de enteros normales
```rust
let x = 1;
let y = x;
```

tanto `x` como `y` se pueden seguir utilizando y daran 1, ya que en la parte de `y = x` tienen implementada por **defecto** la funcion copy trade. Cosa que el String no tiene