	Si una función recibe un String,
	la propiedad se mueve.
	
	Si recibe &String,
	la propiedad se presta.

El [[Ownership]] dicta que pasar un valor a las [[Funciones]] estas transfieren su propiedad (mover el valor). Esto significa que la variable original ya no se puede usar después de la llamada a la función, a menos que la función devuelva el valor o se utilicen [[Referencias]] osea un [[Borrowing]]

Es decir yo tengo una funcion que devuelve un String s: 
```rust
fn muevo_return(s: String) -> String {
    s
}
```
Y ahora tengo este programa 
```rust
let sy: String = String::from("sy");
let sc: String = muevo_return(sy);

println!("{}", sy);
```

Imaginemos que el String es un simple libro, la persona A es sy y la persona B es sc.
Nosotros al principio tenemos el libro, ahora se lo pasamos a la funcion, esta devuelve el libro y se lo da a sc. En este punto yo no tengo ningun libro, sc es el que tiene actualmente ese libro. Cuando hacemos ese print basicamente nos esta pidiendo un libro que no tenemos! Por eso da error.

Para este problema se puede solucionar pidiendo prestado, [[Borrowing]]