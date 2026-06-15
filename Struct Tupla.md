Es una [[Struct]] tipo [[Tuple]] que se hace de la siguiente manera
```rust
struct RGB(i32, i32, i32);
```

Donde para acceder a  un dato es igual que en una [[Struct]] normal, pero aca como los campos no tienen nombre se buscan por indice
```rust
let color: RGB = RGB(100, 55, 22);
println!("{}", color1);
```

Se pierde detalle pero si se entiende en el codigo llega a ser util