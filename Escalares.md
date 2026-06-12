

Un tipo **escalar** representa un único valor concreto. No son muy diferentes a los que ya se usan en otros lenguajes como C++ o Python. Rust tiene cuatro tipos escalares principales:

## 1. Enteros
Representan números sin parte decimal. En Rust los definimos según su tamaño en bits:

| Tamaño | Con Signo | Sin Signo |
| :--- | :--- | :--- |
| **8 bits** | `i8` (de -128 a 127) | `u8` (de 0 a 255) |
| **16 bits** | `i16` | `u16` |
| **32 bits** | `i32` *(predeterminado)* | `u32` |
| **64 bits** | `i64` | `u64` |
| **128 bits** | `i128` | `u128` |
| **Arch (CPU)** | `isize` | `usize` |

> [!NOTE]
> `isize` y `usize` asumen el número de bits según la arquitectura de la CPU del sistema (32 bits o 64 bits).

```rust
let x: i32 = -1; // Con signo (i32)
let y: u8 = 5;   // Sin signo de 8 bits
```

Nota individual: [[i32]]

---

## 2. Flotantes
Representan números decimales. Rust maneja dos tipos de coma flotante:
- `f32`: Precisión simple (32 bits).
- `f64`: Precisión doble (64 bits, *predeterminado*).

```rust
let z: f64 = 1.5;
```

Nota individual: [[f64]]

> [!WARNING]
> No se pueden realizar operaciones aritméticas entre diferentes tipos de datos directamente. Por ejemplo, `u8 + u16` no es válido, ni tampoco `i8 + f32`. Para lograrlo, debes usar [[Casting]].

---

## 3. Booleanos ([[bool]])
Solo pueden tener dos valores: `true` o `false`. Ocupa 1 byte de tamaño.

```rust
let es_activo: bool = true;
```

---

## 4. Caracteres ([[char]])
Representa un valor escalar Unicode de 4 bytes. Esto significa que puede almacenar mucho más que un caracter ASCII (letras con acentos, caracteres chinos, etc.). Se define siempre con comillas simples `'`.

```rust
let caracter: char = 'z';
let letra_acentuada: char = 'ñ';
```
