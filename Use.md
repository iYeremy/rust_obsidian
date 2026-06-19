Sirve para importar el modulo completo y no escribir toda la jerarquia de modulos

Sin use, en el main escribiriamos
```rust
matematicas::algebra::suma(2,3);
```

pero con el use solo se escribe la funcion
```rust

use matematicas::algebra::suma;

fn main() {
    suma(2,3);
}
```

Tambien se puede importar el modulo completo
```rust
use matematicas::algebra;

algebra::suma(2,3);
```

Y destaca porque puede hacerse multiples importanciones:

```rust
use std::cmp::{max,min};
```

es equivalente a:
```rust
use std::cmp::max;
use std::cmp::min;
```

Tambien se pueden colocar alias a modulos/funciones 
```rust
use std::io::Result as IoResult;
```

O llamar a todos los modulos/funciones (no es recomendado)
```rust
use std::io::*;
```