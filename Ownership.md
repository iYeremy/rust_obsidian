Es un modelo de gestión de memoria determinista (sin recolector de basura) famoso principalmente por el lenguaje Rust. Se basa en reglas estrictas sobre quién "posee" los datos en tu código.

**Las reglas de Rust:**

1. Cada valor en Rust tiene una variable que es su dueña (su propietaria).
2. Solo puede haber **un dueño a la vez**.
3. Cuando el dueño sale del alcance (ámbito), el valor se elimina automáticamente. 

- **Ventajas:** Ofrece un rendimiento extremadamente alto, ya que la memoria se libera de forma predecible y exacta en el momento en que ya no se necesita. Garantiza la seguridad de la memoria y evita errores como punteros nulos o fugas. 

- **Desventajas:** Tiene una curva de aprendizaje muy pronunciada. El compilador te obligará a escribir el código de una manera muy específica para cumplir con las reglas de propiedad

**Ejemplo:**
```
fn main(){
	let a: &str = "Hola";
	println!("{}, Como estas", a)
	// continua el codigo sin volver a utilizar a
}
```
Aca el stack esta vacio, al crear "a" como [[&str]] en la pila se agrega esa variable, cuando hacemos el print se usa esta variable de la pila, despues se elimina completamente ya que Rust al momento de la copilacion detecto que no se volvio a usar y asi ahorro memoria

**En Rust, la interacción con las variables puede desencadenar dos comportamientos principales que rigen la propiedad: [[Move]] y [[Copy]]**