
Los tipos **compuestos** pueden agrupar múltiples valores en un solo tipo. Rust tiene dos tipos compuestos primitivos por defecto (Tuplas y Arrays), y otros tipos avanzados más flexibles.

## 1. [[Tuple]] (Tuplas)
- Tienen una **longitud fija** (no pueden crecer ni encogerse).
- Pueden almacenar diferentes tipos de datos.
- Se almacenan directamente en el **Stack**.

```rust
let tupla: (u16, f32, bool) = (12, 15.325, false);
```

---

## 2. [[Array]] (Arreglos / Arrays)
- Tienen una **longitud fija**.
- Todos los elementos deben ser del **mismo tipo**.
- Se almacenan directamente en el **Stack**.
- Se declaran indicando el tipo y la cantidad de elementos separados por `;` (ej. `[Tipo; tamaño]`).

```rust
let array: [i8; 4] = [1, 2, 3, 4];

// Para acceder a un elemento se usa arr[indice]
let var0: i8 = array[0];
```

> [!TIP]
> Si queremos recorrer un array o cualquier colección de forma cíclica, Rust proporciona diferentes tipos de iteraciones y [[Ciclos]].

---

## 3. [[Vec|Vec<T>]] (Vectores)
- Colecciones dinámicas (pueden crecer y encogerse en tiempo de ejecución).
- Todos los elementos deben ser del mismo tipo.
- Se almacenan en el **Heap**.

---

## 4. [[String]] (Cadenas dinámicas)
- Cadenas de texto dinámicas, mutables y con propiedad (se almacena en el **Heap**).
- A diferencia de los literales de texto de tamaño fijo (`&str`), permite modificar e interactuar con texto variable.

---

## 5. [[Struct]] (Estructuras)
- Permiten crear tipos de datos personalizados agrupando campos clave-valor.
- Son la base para la programación orientada a datos y comportamiento en Rust.

---

## 6. [[&str]] (Cadenas)
- es una referencia inmutable a una secuencia de caracteres codificados en UTF-8
- No posee los datos por sí mismo, sino que apunta a una porción de memoria donde ya existe una cadena