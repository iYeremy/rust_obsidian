Permite acceder al modulo del padre
```rust
mod matematicas {

    fn helper() {}

    pub mod algebra {

        pub fn algo() {
            super::helper();
        }
    }
}
```

`super` sube un nivel

La jerarquia seria 
```bash
crate
└── matematicas
     ├── helper()
     └── algebra
          └── algo()
```
