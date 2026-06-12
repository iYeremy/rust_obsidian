# Tuple (Tuplas)

Tipo de dato compuesto y heterogéneo de longitud fija.

## Características
- **Tamaño:** Fijo. No puede crecer ni decrecer una vez declarada.
- **Tipos:** Puede agrupar valores de diferentes tipos (ej. `(i32, f64, char)`).
- Se almacena directamente en el **Stack**.

## Ejemplo 
```rust
let tupla: (i32, f64, bool) = (500, 6.4, true);

// Acceso por índice con punto:
let entero = tupla.0;
let flotante = tupla.1;
```
