Es un conjunto de código reutilizable (funciones, structs, módulos, etc.) que puedes usar en otros programas.

Una libreria ene Rust es un [[Crates|Create]] reutilizable que contiene codigo para ser usado en otros proyectos, no para ejecutarse directamente

Para crear una libreria desde 0 y tipo binario se usa el comando:
```bash
cargo new hola_libreria --lib
```

y generaria un
```bash
src/lib.rs
```

Donde se pueden agregar modulos y funciones, en este caso solo se agrega una simple funcion
```rust
pub fn saludar() {
    println!("Hola");
}
```

> Si se desea acceder al modulo del padre para alguna funcion se puede usar [[Super]].

y en el main usar
```rust
use mi_proyecto::saludar;

fn main() {
    saludar();
}
```



