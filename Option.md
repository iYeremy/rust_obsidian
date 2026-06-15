Rust no tiene **null o nullptr** ya que por ejemplo en Java si pasaba algo como
```java
String nombre = null;

nombre.length();
```
Nos tiraba un ==NullPointerException== y por eso se decidio que rust no implementaria este concepto ya que es responsabilidad del programado que sus variables no apunten a algo que no existe por error. Entonces se evito usar esta variable que representa "no hay nada"

En vez de esto se usa las [[Enumeraciones]], en este caso el Option:
```rust
enum Option<T> {
    Some(T),
    None,
}
```

Esto significa:
```rust
Some(valor)
```
o
```rust
None
```

Por ejemplo:
```rust
let nombre = Some("Yeremy");
```
o
```rust
let nombre: Option<&str> = None;
```

Entonces por ejemplo si se ve `Option<String>` se debe pensar si un String puede existir o no.

En Rust no podemos usar directamente `let nombre: Option<String> = None;`, debemos usar obligatoriamente un `match`: 
```rust
match nombre {
    Some(n) => println!("{}", n),
    None => println!("No hay nombre"),
}
```
Rust te obliga a pensar en el caso vacío.