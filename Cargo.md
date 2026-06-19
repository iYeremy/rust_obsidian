Es el sistema oficial de compilación y gestor de paquetes para el lenguaje de programación [[Rust]]

Cuando creamos un proyecto con cargo se nos genera todo lo necesario para ser considerado un paquete ubicado en el ==cargo.toml==
![[Pasted image 20260615023608.png]]

Normalmente se hace los binarios en source y se modifica el main.rs. Entonces para hacer el codigo modular debemos crear una [[Libreria]]

En las dependencias Cargo descarga automaticamente la crate desde crates.io