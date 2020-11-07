## **Generar Cartas Aleatorias:**
 Este algoritmo es utilizado para obtener el numero de cartas que se le soliciten de forma aleatoria para poder agregarlas a la deck del jugador. Esto es de por medio de un Random, y un arreglo que tiene los nombres de las diferentes cartas, donde se seleccionan las que yo indique y me devuelve otro arreglos con las cartas generadas.

## **Lectura de Json:**
Este es un algoritmo que se utiliza para poder leer los archivos .json relacionados con las cartas. Este algoritmo también utiliza Jackson para poder des-serializar los mensajes por medio de texto, extrayendo el mismo por un objectmapper que se encuentra en una clase especifica para que nos realice esa función aunque también donde se va a llamar a ese objeto de deben utilizar algunos métodos adicionales para que se ejecute de la forma correcta

## **Comunicación de Servidor y Cliente :**
Este algoritmo se crea para que funcione la conexión entre el Servidor y el Cliente y exista comunicación entre ellos. Donde se da la creación de un Socket en una clases abstracta para determinar cual contiene un método de inicio, parar y finalizar conexión que se implementan para determinar el estado de la comunicación el canal de comunicación.

## **Modificación de la vida y la mana de los jugadores :**
Este se realizar por medio de operaciones matemáticas implementadas en métodos complementarios para que cuando suceda un ataque se le disminuya. Entonces el jugador recibe el ataque, por lo que al recibirlo se utiliza el método de vida, donde se le aplica el ataque y se retorna la vida que tiene el jugador, de igual forma funciona con la mana cuando un jugador invoca a una carta, el costo de la misma va al método mana aplica el rebajo del costo, retornando la mana del jugador y por establecimiento esta se regenera un 25% por lo que pasa por otro método para que se aumente.

