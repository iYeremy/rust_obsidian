Por defecto todo es privado.

```rust
mod matematicas {

    pub fn sumar(a:i32,b:i32)->i32{
        a+b
    }
}
```
Puede accederse con 
```rust
fn main() {
    println!("{}", matematicas::sumar(3,5)); // <- modulo::funcion_asosiada
}
```
