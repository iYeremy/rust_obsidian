A medida que el codigo crece es mejor ir separando en varios archivos para tener el proyecto organizado y escalable. Se nos permite esto por medio de la herramienta [[Cargo]]

Se organiza de manera ascendente de la siguiente manera iniciando con los [[Paths]]

Entonces en vez de crear un modulo en el mismo archivo
```rust
mod matematicas{
}
```

se puede poner encima del main
```rust
mod matematicas;
```

y crear 
```bash
src/
├── main.rs
└── matematicas.rs
```

y dentro de matematicas colocar funciones que posiblemente vayamos a usar en el main
```rust
mod matematicas;

fn main() {
    println!("{}", matematicas::suma(2,3));
}
```

De esta misma forma se pueden armas [[Subdirectorios]]

Un arbol comun de directorios es
```bash
src/
│
├── main.rs
├── lib.rs
│
├── config.rs
├── error.rs
│
├── models/
│     ├── mod.rs
│     ├── usuario.rs
│     └── producto.rs
│
├── services/
│     ├── mod.rs
│     ├── auth.rs
│     └── db.rs
│
├── utils/
│     ├── mod.rs
│     └── logger.rs
│
└── api/
      ├── mod.rs
      ├── routes.rs
      └── handlers.rs
```

donde mod sea la llamada de los modulos y se tiene en cuenta que la sintaxis es:

- `mod` → declarar modulos.
- `pub` → hacer algo visible.
- `use` → importar nombres.
- `crate::` → empezar desde la raiz.
- `super::` → subir un nivel.
- `pub use` → reexportar.
- `Cargo.toml` → agregar librerias externas.
- `lib.rs` → API publica de la crate.
- `main.rs` → ejecutable.
- `workspace` → varios proyectos relacionados.