Una funcion asociada es una donde no recibe el self en sus parametros
```rust
struct Persona{
	nombre: String,
	edad: i8
}

impl Persona{
	fn nuevo_joven(nombre: String) -> Persona {
		Persona{
			nombre,
			edad: 17,
		}
	}
}
```
Donde la funcion `nuevo` no es nada mas que un propio constructor de toda la vida.

Basicamente es una funcion donde puedo crear una estructura sin depender de alguna otra

Osea no necesito que este instanciada para crear una nueva, un claro ejemplo es el [[String]] ya que este es una estructura, donde para crear un String usamos
```rust
let saludo: String = String::from("hola");
```

Es decir `nombre_estructura::funcion_asociada(parametros)`. De la misma forma nosotros podemos instanciar una estructura

```rust
let persona1: Persona::nuevo_joven(String::from("pepe"));
```