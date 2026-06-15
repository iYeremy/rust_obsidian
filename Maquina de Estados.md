Muchas veces al programar, necesitamos modelar una máquina de estados donde un tipo puede transicionar de un estado a otro.  Podemos llevarlo a cabo con [[Enumeraciones]]

```rust
enum EstadoPuerta {
    CerradaConLlave,
    Cerrada,
    Abierta { grados: i8 },  // qué tan abierta está la puerta (0-90 grados)
    Rota { problema: String },
}
```

Compara esto con una estructura de C++ que podría usar muchos campos opcionales:

```rust
struct EstadoPuerta {
    bool esta_cerrada;
    bool esta_cerrada_con_llave;  // cuando es cierto, ` `is_closed` ` también debe ser cierto
    bool esta_rota;

    // qué tan abierta está la puerta, solo cuando ` `is_closed` ` es falso.
    int8_t grados_abierta;

    // por qué está rota la puerta, significativo solo cuando ` `is_broken` ` es cierto.
    std::string problema_rota;
};
```


Este tipo de estructura puede fácilmente llevar a estados inválidos, así que hay que tener cuidado al implementar la lógica de esta clase para mantener sus invariantes.

Esto también se podía hacer antes usando union``, o un enfoque más moderno usando ` `std::variant``, pero Rust proporciona una forma mucho más limpia de expresar esto y también usarlo luego con expresiones exhaustivas y poderosas match.

Con match usamos
```rust
match estado {
    EstadoPuerta::CerradaConllave => println!("Esta cerrada con llave"),
    EstadoPuerta::Cerrada => println!("Esta cerrada"),
    // ...
}
```
Y dependiendo el estado en que se encuentre imprimira una u otra cosa

Rust te obliga a manejar todos los casos.