
Las implementaciones son funciones que se le agregan a una especifica [[Struct]].
Estas se dividen en [[Funciones Asociadas]] y [[Métodos]], como se agregan? usando el keyword `impl`
```rust
struct Humano{
	vida: i32,
	nombre: String,
	magia: bool,
}

impl Humano {
	// funciones
}

```
Donde 
Funciones asociadas: No reciben self en general

Métodos: Reciben self, &self o &mut self (se usan referencias para el [[Ownership en funciones]])