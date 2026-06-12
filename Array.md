
Tipo de dato compuesto y homogéneo de longitud fija.

- **Tamaño:** Fijo en tiempo de compilación. No puede cambiar de tamaño.
- **Tipos:** Todos los elementos deben ser del mismo tipo.
- Se almacena directamente en el **Stack**.

```rust
// Declaración: [Tipo; tamaño]
let array: [i32; 3] = [10, 20, 30];

// Acceder a un elemento:
let primer_elemento = array[0];
```
