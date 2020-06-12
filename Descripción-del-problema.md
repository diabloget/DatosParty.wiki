## Descripción de programa:  
El programa utiliza listas enlazada de distintos tipos para poder mover los jugadores entre diferentes casillas con movimientos que lo permitan sus referencias. Los distintos colores en las casillas activaran secuencialmente diferentes actividades o acciones al jugador que caiga en estos. 
El jugador tiene la posibilidad de poder moverse por diferentes fases en el mapa del tablero. En cada una de estas casillas el jugador tendrá diferentes posibilidades de como aumentar sus monedas, disminuir sus monedas o también la activación de un evento.  
Los eventos se a través de una baraja virtual de cartas que contiene el evento. Para poder programar se utiliza un ADT de tipo pila, que simula una baraja de cartas revueltas. Al agotarse las cartas las recolecta y revuelve nuevamente. 
Al editar valores de los jugadores como monedas, estrellas, posiciones. La interfaz gráfica utiliza métodos que refrescan su visibilidad y hacen a los jugadores visibles sus valores para que la continuidad del juego fluya y se puedan observar progresos y jugadores. 
El programa igualmente maneja datos reglamentarios como el control de las rondas, la cantidad de movimientos de un jugador tras lanzar los dados y la activación de minijuegos tras concluir una ronda o darse un encuentro de jugadores. Un encuentro de jugadores sucede cuando un jugador pasa por la casilla de otro jugador y entonces se activará un duelo de ellos dos, el ganador puede quedarse en su posición. El perdedor tendrá que cambiar. Adicionalmente agregamos la opción de que en caso de la perdida en el duelo del jugador que estaba en su turno, este será castigado con ir a la isla.  
Los minijuegos que contiene el programa son:  
* **Simon:** juego de seguir y recordar la iluminación dada aleatoriamente por el programa.  
* **BlackJack:** juego de casino, el jugador con mayor conteo de cartas sin pasarse de 21 gana.  
* **Connect4:** juego de mesa tradicional donde se tiene que colocar cuatro fichas seguidas del mismo color, sea diagonal, horizontal y vertical.  
* **TikTakToe:** juego conocido como gato, gana quien coloque tres piezas consecutivas en diagonal, horizontal o vertical.  
* **Rock Paper Scissor:** encuentro que gana quien decida el movimiento que supere al otro.  
* **Parejas:**    
