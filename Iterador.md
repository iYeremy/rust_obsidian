Es una estructura de datos.

el tipo de dato exacto que devuelve es una estructura de la librería estándar llamada `SplitWhitespace`

¿Qué hay dentro de esa estructura?
En lugar de copiar el texto, la estructura SplitWhitespace es increíblemente ligera. Por dentro, solo guarda dos cosas:

Una [[Referencias|referencia]] (un puntero de solo lectura &str) al string original (input).

La posición actual (un número índice) desde donde está leyendo.

No duplica el texto en la RAM. El [[String|string]] original sigue estando en un solo lugar de la memoria, y este iterador simplemente tiene "ventanas" apuntando a los trozos de ese mismo texto.