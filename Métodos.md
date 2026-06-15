Un metodo o tambien conocido como funcion no asociada no es mas que una funcion implementada de una estructura donde no se referencia a si mismo (ya sea mutable o no).
```rust
struct Persona {
    nombre: String,
}

impl Persona {
    fn saludar(&self) {
        println!("Hola {}", self.nombre);
    }
}
```
donde la funcion `saludar` tiene como parametro una referencia si mismo, es decir que esa funcion recibira una estructura y se sobre entiende que sera la estructura Persona en la cual se aplique la funcion.

Tambien se puede usar `&mut self` para modificar algo de una instancia en una estructura Persona.

Para usar el metodo seria:
```rust
let test: Persona = Persona{String::from("calabaza")};

test.saludar();
```

Y como se ve no hace falta colocar el self ya que el propio Rust entiende que estamos hablando de la persona test en esa funcion