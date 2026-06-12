Es un intervalo de tiempo durante el cual
una referencia es válida.

Rust normalmente los deduce.

Un ejemplo seria 
```rust
let nombre = String::from("Yeremy");

let r = &nombre;

println!("{r}");
```

`nombre` ---> String 
`r `--> String
entonces todo bien ya que `r` vive menos tiempo que `nombre`

Un mal ejemplo seria
```rust
let r;

{
    let nombre = String::from("Yeremy");
    r = &nombre;
}

println!("{r}");

```
aqui `nombre` vive hasta cuando termina el bloque, mientras que r sigue existiendo. Entonces r tiene memoria liberada, esto Rust lo prohibe

Entonces aqui aplica una regla de las [[Referencias]] donde una referencia NO puede vivir mas tiempo que el dato al que apunta
osea: 
	BIEN
	`nombre` ---> String 
	`r `--> String

	MAL
	nombre ───> "Yeremy"
	
	(nombre muere)
	
	r ─────────> ???

## Donde aparecen explícitamente??

Cuando hay varias referencias y Rust no sabe cuál devolver.

```rust
fn mayor(a: &str, b: &str) -> &str {    
	if a.len() > b.len() {        
		a    
	} else {        
		b    
	}
}
```

Rust pregunta:
¿La referencia retornada viene de a? ¿Viene de b? ¿Cuánto tiempo vivirá?

No puede saberlo entonces da error

---

## Solución

```rust
fn mayor<'a>(a: &'a str, b: &'a str) -> &'a str {    
	if a.len() > b.len() {        
	a    
	} else {        
	b    
	}
}
```
# ¿Qué significa 'a?

No es una variable como tal

Significa: Existe un lifetime llamado 'a

Y esta función dice: 
- a tiene lifetime 'a
- b tiene lifetime 'a
- el retorno tiene lifetime 'a


o sea la referencia devuelta no puede vivir más que las referencias recibidas.
