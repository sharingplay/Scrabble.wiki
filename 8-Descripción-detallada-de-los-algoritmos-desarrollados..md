**Adjacents:**
* Seters: establece los nodos adjacentes a cada uno, tomando en cuenta los casos especiales de la cuadricula. Tipo: void

**Bolsa:**
* Repartir: distribuye 7 fichas aleatoriamente a cada jugador. Tipo: void
* Crear: crea un array de 100 espacios el cual contiene las fichas a utilizarse en el juego. Tipo: void

**Palabra**
* Verificar: Encuentra si los nodos adjacentes tiene fichas donde estas fichas formen una palabra. Esta llama a la función que lee las palabras. Tipo: boolean
* LeerAbajo: lee hacia abajo y busca la palabra en el diccionario. Tipo: boolean
* LeerDerecha: lee hacia la derecha y busca la palabra en el diccionario. Tipo: boolean
* AsignarPuntuación: asigna puntuación de acuerdo a la palabra y a los comodines establecidos en el tablero. Tipo: int
* VolverFicha: función que retorna palabras que no están en el diccionario y tampoco fueron aceptadas por el experto. Tipo: void
* QuitarAbajo: función que devuelve las fichas al jugador que intento formar una palabra hacia abajo, es llamada por VolverFicha. Tipo: void
* QuitarDerecha: función que devuelve las fichas al jugador que intento formar una palabra hacia la derecha, es llamada por VolverFicha. Tipo: void

**Lista**
* InsertarFinal: añade un nodo al final de la lista. Tipo: void
* InsertarInicio: añade un nodo al inicio de la lista, intercambiando Head. Tipo: void
* Display: recorre la lista y la muestra en consola. Tipo: void 
* GetNode: recibe coordenadas en x, y y busca segun estos atributos en la lista de nodos. Tipo: nodo*

**Tablero**
* Generar: crea el tablero, establece [x,y], los adjacentes y los comodines del tablero. Tipo: void
* Acomodar: Busca el nodo y acomoda la ficha de forma que quede en linea con el tablero. Tipo: nodo*
* Quitar: no permite colocar fichas en posiciones "prohibidas" y retorna la ficha al jugador. Tipo: nodo*
* Puntuación: Establece los comodines del tablero, pts extra, dobles de palabra, etc. Tipo: void
* ImprimirPosiciones: imprime las posiciones [x,y] de los nodos que se estan creando. Tipo: void
* ImprimirLetra: imprime la letra en consola, en una simulacion de tablero separando los nodos por "," y las lineas con []. Tipo: void