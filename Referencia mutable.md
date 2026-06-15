
A diferencia de las [[Referencias]] inmutables, tambien se puede agregar como parametro a una funcion una referencia mutable
```rust
let mut x = String::from("Hola ");

fn agregar_mundo(y: &mut String){
	y.push_str(string: "mundo")
}

let z = agregar_mundo(&mut y);

```