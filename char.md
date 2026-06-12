
Representa un punto de código escalar Unicode en Rust.

- **Tamaño:** 4 bytes (32 bits).
- **Sintaxis:** Se delimita utilizando comillas simples (ej. `'a'`, `'ñ'`).
- Se almacena directamente en el **Stack**.

A diferencia de lenguajes como C o C++ donde un `char` ocupa 1 byte (ASCII), el tipo `char` en Rust representa un valor Unicode de 4 bytes, permitiendo soportar múltiples alfabetos, acentos y otros caracteres de manera nativa.
