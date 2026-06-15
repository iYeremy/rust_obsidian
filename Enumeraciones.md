Las enumeraciones no es solo un conjunto de valores para elegir como en otros lenguajes, es un conjunto de **valores etiquetados**


Se pueden usar  como en otros lengujaes, cuando uno quiere expresar que un valor debe ser una de un conjunto limitado de opciones predefinidas. Ni mas ni menos, `enum Color { Rojo, Verde, Azul, Amarillo, ... }`

Tambien los enums de Rust son la raja para representar los estados reales de algo 
Por ejemplo: se sabe que la temperatura viene en 3 escalas:

- Celsius
- Fahrenheit
- Kelvin


Si guardas solo un número, ¿cómo sabes en qué escala está?

En otros lenguajes, guardarías:

```c++
temp_value: numero
temp_scale: string o enum
```

Rust te permite ponerlos en un solo campo:
```rust
enum Temperature {
    Celsius(f32),
    Fahrenheit(f32),
    Kelvin(f32)
    AbsZero,
}
```

Y se pueden llamar 
```rust
let a = Temperature::Celsius(100.4);
let b = Temperature::Kelvin(42.5);
```

tanto a como ve son del mismo tipo `Temperature` pero contienen cosas distintas
Basicamente se pueden almacenar datos ahi dentro.

Por otro lado combina muy bien con el [[Struct ]]ya que cada variante puede comportarse como una mini-struct.
```rust
struct Login {
    usuario: String,
    password: String,
}

enum Evento {
    Login {
        usuario: String,
        password: String,
    },

    Logout,
}
```

Y se observa que `Evento::Login` tiene campos de un struct por eso se puede entender este concepto como
	Struct = una forma
	Enum = varias formas posibles

Y usar el [[Match]] para elegir que pasara entre los diversos estados 