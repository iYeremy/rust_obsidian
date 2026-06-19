Un tipo que puede adoptar varias formas mutuamente excluyentes.
```rust
enum Estado {
    Encendido,
    Apagado,
}
```
Solo puede estar en una variante a la vez.
Entonces necesitamos una estructura de control, match hace eso

Es una estructura de control que permite analizar un valor y ejecutar código según su forma o contenido.
```rust
match valor {
    patron1 => println!("caso 1"),
    patron2 => ...
    _ => ... //<- "_" permite que los estados no incluidos pasen aca
}
```

- Exhaustivo: todos los casos deben estar cubiertos.
- Funciona especialmente bien con `enum`.
- Puede extraer datos de las variantes.
- Devuelve valores.