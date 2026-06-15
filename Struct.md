

Son como los objetos en POO, por defecto las estructuras son inmutables, si queremos que un campo de una estrucutra sea mutable debemos hacer todos los campos mutables osea toda la estructura mutable.

```rust
struct Humano{
	// campos
	vida: i32,
	nombre: String,
	magia: bool,
}
```

Si se quiere modificar la struct un ejemplo seria con [[Funciones]] donde convirtamos a un humano en tanque:
```rust
fn es_tanque(n: String) -> Humano {
	struct Humano{
		vida: 200,
		nombre: n,
		magia: false,
	}
}
```

Pero  como se ve, el parametro n es redundate y podemos ahorrarnos un poco de texto ya que Rust sabe si el parametro que recibe tiene el mismo nombre a un campo del struct entonces se lo asigna automaticamente
```rust

fn es_mago(nombre: String) -> Humano {
	struct Humano{
		vida: 50,
		nombre,
		magia: true,
	}
}
```

Y lo instanciamos facilmente como si fuera una variable mas:
```rust
let maguito: Humano = es_mago(String::from("Pepe"));
```

Tambien podemos "copiar" los datos de una instancia y simplemente cambiar lo que nos convenga, Rust lo detecta automaticamente
```rust
let maguito2: Humano = Humano {
	nombre: String::from("Tom"),
	..maguito // <- aca toma los valores del maguito que se instancio antes
}
```

Si quiero acceder digamos al nombre (un get) simplemente usamos:
```rust
let nombre_mago = maguito.nombre;
```

--- 

Y normalmente para imprimir una estructura normalmente es necesario usar los [[Traits]], en especifico el Debug al inicio del codigo
```rust
#[derive(Debug)]
```

Luego usar el println:
```rust
println!("{:?}", maguito2)
```

---


> En grandes rasgos tambien se usa el concepto [[Custom Lifetime]] para mantener la liberacion de memoria ordenada.