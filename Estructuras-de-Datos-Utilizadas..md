## Lista Enlazada Simple  
Corresponde a una estructura lineal que con regularidad maneja un único tipo de dato (génerico) y algunas referencias a estos. Se le llama Simple porque los nodos que contienen dichos datos solo apuntan con una única referencia hacia su nodo sucesor, por lo que a la hora de necesitar un dato específico de la lista, ésta solo se puede recorrer en un único sentido.

## Lista Doblemente Enlazada  
Estructura lineal, similar a su hermana la Lista Enlazada Simple, con la diferencia de que sus nodos tienen también referencias hacia su antecesor, por lo que a la hora de recorrerla podremos ir en ambos sentidos (hacia delante y hacia atrás).

## Lista Circular Simple y Doblemente Enlazada  
Estructuras lineales, ambas son llamadas Listas Circulares debido a que el nodo que está en uno de sus extremos cuenta con una referencia hacia el nodo del extremo opuesto de la lista. La diferencia entre la Simple y la Doble en este caso es la misma, lo que las diferencia son las referencias presentes en sus nodos, que pueden ser simples (en un solo sentido) o dobles (ambos sentidos). Además, en el caso de la Circular Doble, cabe resaltar que ambos extremos tienen referencias hacia el otro, en la simple solo un extremo referencia al otro y no viceversa. 

## Descripción Stack
El stack es un conjunto de datos manejados en orden para que el ultimo que entre, sea el primero en salir. Por eso, se le llama pila ya que funciona como una pila de objetos, para adquirir uno de abajo, primero se tienen que quitar todos los de arriba. Las funciones básicas dan la posibilidad de adquirir y quitar el objeto de arriba (pop), observar sin quitar el objeto de arriba (peek) o agregar un nuevo objeto por encima (push).    
