Rust tampoco utiliza excepciones como Java para el manejo de errores. Por ejemplo:

```java
int resultado = 10 / 0;
```

Provocaría una excepción en tiempo de ejecución.

En Rust se decidió que los errores recuperables debían formar parte del sistema de tipos, obligando al programador a manejarlos explícitamente.

Para esto se utiliza otra [[Enumeraciones|Enumeración]], llamada `Result`:

```rust
enum Result<T, E> {    
	Ok(T),    
	Err(E),
}
```

Esto significa:

```rust
Ok(valor)
```
o
```rust
Err(error)
```

Por ejemplo:

```rust
let division: Result<i32, &str> = Ok(5);
```

o

```rust
let division: Result<i32, &str> = Err("Division por cero");
```

Entonces, por ejemplo, si se ve:

```rust
Result<String, Error>
```

se debe pensar que una operación puede devolver un `String` si tuvo éxito o un `Error` si algo salió mal.

Un caso muy común es leer desde teclado:

```rust
use std::io;let mut entrada = String::new();io::stdin().read_line(&mut entrada);
```

La función `read_line()` devuelve:

```rust
Result<usize, Error>
```

porque la lectura puede salir bien o puede fallar.

En Rust no podemos asumir directamente que la operación fue exitosa. Debemos manejar ambos casos mediante un `match`:

```rust
match io::stdin().read_line(&mut entrada) {    
	Ok(bytes) => println!("Se leyeron {} bytes", bytes),    
	Err(e) => println!("Error: {}", e),
}
```

Rust obliga a pensar tanto en el caso exitoso como en el caso de error.

En muchos ejemplos aparece:

```rust
io::stdin().read_line(&mut entrada).unwrap();
```

`unwrap()` extrae el valor contenido en `Ok(...)`.

Si el resultado es:

```rust
Ok(valor)
```

devuelve dicho valor.

Pero si el resultado es:

```rust
Err(error)
```

el programa termina inmediatamente mostrando información del error.

Por eso `unwrap()` suele utilizarse únicamente en ejemplos simples o cuando estamos completamente seguros de que la operación no puede fallar.