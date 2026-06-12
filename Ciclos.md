Rust provee de 3 tipos de ciclos:

1.  **Loop**
	 bucle infinito que se detiene solamente si se le coloca un break. Util para menus de consola. 
	 ```
	 let mut contador: i8 = 0;
	 loop {
		 if contador == 3 {
			 println!("Se rompio jaja");
			 break;
		 }
	 }
	 ```
	 
2.  **While**
	 funciona exactamente igual que en C++
3.  **For**
	 ciclo que itera dependiendo de la condicion e ira iterando, el rango puede escribirse como 1..4 para que itere (1,2,3), si se desea iterar hasta 4 entonces 1..=4
	 ```

    let a = [10, 20, 30, 40, 50];

    for elemento in a.iter() {
        println!("El valor es: {}", elemento);
    }
	 ```