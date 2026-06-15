Cuando necesitamos expresar que un tipo puede ser diferente en tiempo de ejecución (polimorfismo) podemos usar las [[Enumeraciones]]. Ejemplo:

```rust
enum Animal {
    Perro,
    Gato,
    Pajaro,
}

match animal {
    Animal::Perro => ladrar(),
    Animal::Gato => maullar(),
    Animal::Pajaro => cantar(),
}
```

En otro lenguaje se podria haber modelado esto usando herencia, pero Rust no soporta herencia , así que esta es la forma típica de modelar polimorfismo en tiempo de ejecución donde sabes de antemano qué variantes son posibles.

> Aparte: dyn Trait es la alternativa que se usa cuando no sabes en tiempo de compilación qué variantes de tiempo de ejecución habrá.
