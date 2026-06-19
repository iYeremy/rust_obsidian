Es solo una carpeta dentro de otra carpeta principal

```rust
src/
│
├── main.rs
└── matematicas/
     ├── mod.rs
     ├── algebra.rs
     └── geometria.rs
```

donde mod.rs:
```rust
pub mod algebra;
pub mod geometria;
```

y algebra.rs:
```rust
pub fn suma(a:i32,b:i32)->i32{
    a+b
}
```

para que en el main se pueda usar`
```rust
matematicas::algebra::suma(3,4);
```