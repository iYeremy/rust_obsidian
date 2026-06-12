Como todo lenguaje tiene funciones para reutilizar codigo, con 
`fn nombre(nombre_parametro: tipo_parametro) {codigo}` es el estandar para definir una funcion.

Si una funcion devuelve algunos [[Tipos de datos]] se realiza una asignacion a la funcion y al terminar este debe retornar dicha asignacion
```
fn numero4() -> i8{
	let x = 4;
	return x;
}
```

Por covencion de Rust tambien se puede directamente quitar el return y el ; , quedando como
```
fn numero4() -> i8{
	let x = 4;
	x
}
```
Y funcionaria practicamente igual.
