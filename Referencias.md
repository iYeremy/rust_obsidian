Una referencia es una forma de acceder a un dato sin convertirse en su propietario.
```rust
let nombre = String::from("Yeremy");

let r = &nombre;

//Owner: nombre

//Referencia: r
```
Ambos pueden acceder al mismo dato, pero solo `nombre` es responsable de liberarlo.

Evitan transferir ownership cuando solo necesitamos usar un valor.

Sin referencias:

```rust
fn imprimir(s: String) {    
	println!("{s}");
}
```

La función recibe la propiedad del String.

Con referencias:

```rust
fn imprimir(s: &String) {    
	println!("{s}");
}
```

La función solo obtiene acceso temporal.

Ownership = propiedad

Referencia = permiso temporal de acceso

- No posee el dato.  
- No libera memoria.  
- Es un préstamo temporal.  
- Puede leer el dato.