Son los [[Module|Módulos]] que produce un binario o una libreria.

Los crates son una unidad de compilacion.

Puede ser:
1. Binaria tipo src/main.rs -> Produce un ejecutable.
2. Libreria tipo src/lib.rs ->  Produce una libreria reutilizable.

Un mismo [[Packages|Package]] puede tener ambas

Ya en codigo representa la raiz del proyecto
```rust
crate::matematicas::algebra::suma()
```

Tiene particularidades con:

# pub(crate)


Visible solo dentro de la crate.

```
pub(crate) fn helper(){}
```

Muy util para ocultar detalles internos.

# pub(super)

Visible solo para el modulo padre.

```
pub(super) fn helper(){}
```


# pub(in path)

Visible dentro de cierta rama.

```
pub(in crate::matematicas)fn helper(){}
```