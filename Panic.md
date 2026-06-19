Es una [[Macro]]  que detiene la ejecución del programa de forma abrupta ante errores irrecuperables

Cuando el código encuentra una situación que no puede manejar (como dividir un número por cero o acceder a una posición de memoria inexistente), se genera un pánico

```rust
pub fn vector4(){
let vector = vet![1,2,3];
let vet4 = vector[4]; // va a asignar un panic
panic!()"error");
}

```