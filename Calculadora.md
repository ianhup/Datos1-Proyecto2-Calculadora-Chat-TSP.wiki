La calculadora puede interpretar operaciones que utilicen los siguientes símbolos: +, -, *, /, %, ( y ).
También su interpretación es a través de un árbol de expresión utilizando la notación postfija en otras palabras lee el hijo izquierdo, luego el derecho y de ultimo los une por su conector el cual seria el símbolo de expresión.

## **Shunting Yard**

Para implementar el arbol de expresión utilizamos un algoritmo conocido como shunting yard, un algoritmo desarrollado por Edgar Dijkstra. Este algoritmo cambia un array de string el cual contiene la expresión a ser evaluada y la comprende de manera in-fija. Utilizamos shunting yard por que este algoritmo nos da la posibilidad de convertir la notación in-fija a una notación pos-fija también conocida como notacion polaca inversa en ingles reverse polish notation. El algoritmo también utiliza las propiedades de stack y queue. Shunting yard también utiliza dos excepciones diferentes para los paréntesis así es capaz de entender cuando inicia y termina si es que inicia/termina un paréntesis e indica un error en el caso que falte algún paréntesis o haya un paréntesis extra.

## **RPN**

La clase RPN corto para reverse polish notation transforma al shunting yard a su notación postfija y se encarga de calcular la respuesta de la expresión. Para llamar la respuesta utilizamos la función .rpn(). RPN también tiene una excepción la cual se encarga de notar si falta algún elemento en una operación.