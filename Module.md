Nos permiten gestionar nuestros [[Paths]] de manera sencilla

Se crean con `mod`.
```rust
mod matematicas {
    fn sumar(a:i32,b:i32)->i32{
        a+b
    }
}
```

aqui existe 
	```
```	
crate
└── matematicas
```
Pero `sumar()` es privado, osea hay [[Visibilidad]]

Tambien pueden haber submodulos:
```rust
mod matematicas {

    pub mod algebra {

        pub fn suma(a:i32,b:i32)->i32{
            a+b
        }

    }
}
```

Donde ahora la jerarquia es:
```
crate
└── matematicas
    └── algebra
        └── suma()
```
y se usa con
```rust
matematicas::algebra::suma(1,2);
```

Aunque puede llegar a ser molesto escribir modulo por modulo, entonces se puede usar el [[Use]]

Cabe resaltar el mod vs use:

### mod

Le dice al compilador:

> "Este modulo existe."

```rust
mod matematicas;
```

---

### use

Trae nombres al scope actual.

```rust
use matematicas::suma;
```

No crea modulos.
