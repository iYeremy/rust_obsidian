Los **tiempos de vida personalizados**, osea [[Lifetimes]] personalizados permiten enlazar la duración de diferentes referencias. Se definen `'a`, `'b`, etc. Su propósito principal es garantizar que el compilador no permita **punteros colgantes** (referencias a memoria ya liberada).

Si queremos que una [[Struct]] contenga una referencia (en lugar de poseer los datos), debemos anotar el tiempo de vida de esa referencia en la definición de la estructura. Esto le dice a [Rust](https://rust-lang.org/es/) que la estructura no puede vivir más tiempo que los datos prestados.


```rust
// La estructura no puede sobrevivir más allá de la porción de texto (string slice) que contiene.
struct AnuncioPrincipal<'a> {
    texto_anuncio: &'a str,
}

fn main() {
    let anuncio = String::from("¡Oferta especial hoy!");
    let i = AnuncioPrincipal {
        texto_anuncio: &anuncio,
    };
    // 'i' no puede vivir más tiempo que 'anuncio'
}
```

Esto es importante ya que el campo `texto_anuncio` de una instancia es liberado antes de tiempo y despues se le pide un `instancia1.texto_anuncio` el programa puede llegar a cometer errores.
