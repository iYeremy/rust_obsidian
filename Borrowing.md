el **borrowing** es el mecanismo que te permite acceder o utilizar el valor de una variable sin tomar posesión (_ownership_) de él. En lugar de transferir los datos, **se crea una referencia** (usando el símbolo `&`), similar a prestar un libro: puedes leerlo o modificarlo, pero el dueño original sigue siendo el mismo.


El compilador de Rust aplica estrictamente tres reglas fundamentales para garantizar la seguridad de la memoria y evitar errores de concurrencia:

1. **Préstamos por defecto inmutables:** Cuando pides prestado un valor, por defecto no puedes modificarlo. 
2. **Préstamo mutable exclusivo:** Puedes pedir prestado un valor de forma modificable (usando `&mut variable`), pero **no puedes** tener ninguna otra referencia al mismo dato al mismo tiempo. Esto previene el _data race_ (condiciones de carrera).
3. **Referencias válidas:** El compilador se asegura de que las referencias siempre apunten a datos válidos y nunca a memoria que ya ha sido liberada. 

Volvemos al ejemplo que se uso cuando se hablo de  [[Ownership en funciones]]

Ahora nosotros vamos a prestarle ese libro a la funcion, es decir evitar el move que ocurre

```rust
fn imprimir(s: &String) {
    println!("{s}");
}
```
como se ve, en la funcion ahora esta recibe una referencia a un String y la imprime
```rust
let sy = String::from("sy");

imprimir(&sy);

println!("{}", sy);
```
Ahora `sy` apunta a la cadena `"sy"`, mientras que `s` (el parametro que recibe la funcion imprimir) ahora recibe la **referencia** de `sy`, es decir el contenido que tiene el mismo. Por lo tanto `s` apunta a la cadena `"sy"` PERO no la puede modificar! Ahora al imprimir `sy` este copila sin problemas. 

```rust 
let sy = String::from("sy");

let sc = imprimir(&sy);

println!("{}", sy);
```
Como en libros, la persona A (`sy`) tiene el libro, la funcion le pide prestado ese libro y promete no modificarlo (mutable), la funcion imprimio ese libro para sacar una "copia" y darsela a la persona B (`sc`) y despues devolvio el libro a la persona A. Por lo tanto Tanto A como B tienen el mismo contenido!

Es decir antes pasaba la propiedad [[Ownership]] a la funcion, ahora paso la referencia, osea se le presta.

Que pasa si quiero que al prestar tambien sea mutable? en la funcion se agrega 
`(s: &mut String)`