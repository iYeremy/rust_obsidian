Para lograr agregar un valor a una variable por medio de escritura se hace de la siguiente forma

```rust
use std::io;

fn main() {
    let mut entrada = String::new();

    io::stdin()
        .read_line(&mut entrada)
        .unwrap();

    println!("{entrada}");
}
```

donde `use std::io` es el módulo de entrada/salida (_Input/Output_). Basicamente le dice a Rust que se va a usar funcionalidades relacionadas con entrada y salida.

y a su vez se asigna una variable mutable, donde el string estara vacio, esto indicado por el `new` (que es lo mismo a `from("")`) 

Despues io::stdin() es el manejador hacia la entrada estandar

	stdin = teclado
	stdout = pantalla
	stderr = errores

junto a la funcion `read_line` donde le dice a Rust que lea una línea del teclado
hasta que el usuario pulse Enter. Donde tambien esta funcion recibe una [[Referencia mutable]] ya que al darle un string como valor a entrada no necesitamos que ocurra un move y que ahora la funcion sea la propietaria del String. 

Despues esta funcion va a devolver un [[Result]] osea un `Result<usize, Error>` **(`usize` es la cantidad de bits leidos, el string ya fue guardado en `entrada`)** donde si todo salio bien devolvera un `Ok(5)` (digamos Hola\n osea 5 bytes) y si no devuelve un `Err(...)`

Ahi es donde entra el unwrap() donde en vez de que devolvera el valor del Ok o el error y crasheara el programa.

Normalmente no nos interesa el numero de bits de un string por ejemplo (el \n tambien cuenta) entonces no hace falta asignar esta linea a una variable 

Entonces hace:
1. Leer la línea.
2. Guardarla en entrada.
3. Si ocurre un error, detener el programa.