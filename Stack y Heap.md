Normalmente el Stack funciona como una pila LIFO. La region stack es mas rapida que la heap. El Stack es estructurado, en este lugar se encuentra estructuras de size fijo, esta organizado por el que entro de ultimas va a poder salir de primeras, heap es algo mas desorganizado como una nube donde se almacenaran **datos dinamicos**.

![[Pasted image 20260612151752.png]]

Si nosotros quisieramos un array con size indefinido, osea una lista enlazada, normalmente agregamos eso al heap y este nos devuelve un puntero que apunta a esta lista. Como en CC se nos explico, las listas enlazadas son nodos que apuntan a otros nodos, entonces si yo tuviera x->y->z y deseo acceder a z, el SO le pide al Heap un puntero hacia x, x apunta hacia y, y hacia z y asi accedemos a z.

Separa un cachito de memoria en Heap


En esta imagen se encuentra un ejemplo de como se comporta Rust con la region Stack, mostrando que el [[Ownership]] se cumple correctamente al eliminar b y c del stack
![[Drawing 2026-06-12 15.28.59.excalidraw.png]]

