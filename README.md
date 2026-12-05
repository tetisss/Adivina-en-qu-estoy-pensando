# Arbol de Decision Interactivo



###### Juego "Adivina en que estoy pensando" hecho en Python con programacion orientada a objetos y Tkinter. Tarea programada de Taller de Programacion.

###### El programa le hace preguntas de si o no al usuario y trata de adivinar en que esta pensando. Si se equivoca, el usuario le ensena la respuesta correcta y una pregunta nueva para diferenciarla, y el arbol crece y se guarda solo en un archivo.



## Como ejecutarlo?



###### Se necesita tener python instalado.



###### Abrir el archivo Interfaz.py



###### Si quieres usar uno de los arboles de ejemplo, en la pantalla de inicio toca "Cargar arbol desde archivo" y elige uno de la carpeta ejemplos. Si no cargas ninguno, empieza con un arbol por defecto (¿Es un animal?, con Perro y Computadora).





### Como jugar



1. ###### Toca "Iniciar partida".

###### 2\. Piensa en algo y responde Si o No a las preguntas.

###### 3\. Al final el programa pregunta si estabas pensando en su respuesta.

###### 4\. Si acierta, gana. Si falla, te pide en que pensabas, una pregunta que lo diferencie y si para tu respuesta esa pregunta es Si o No.

###### 5\. El arbol se guarda solo despues de aprender, en el archivo que cargaste (o en arbol\_guardado.txt si no cargaste ninguno).



### Formato del txt



###### Un .txt con una linea por nodo, en preorden (primero el nodo, luego todo su lado si y despues todo su lado no). Cada linea empieza con P si es pregunta o R si es respuesta, luego una barra y el texto:





### ARCHIVOS



###### nodo.py              Nodo del arbol

###### arbol.py             ArbolDecision: arbol por defecto y aprendizaje

###### partida.py           Partida: recorrido del arbol

###### gestor\_archivos.py   GestorArchivos: guardar y cargar el arbol

###### interfaz.py          Interfaz: ventana con Tkinter

###### pruebas.py           Pruebas automaticas

###### ejemplos/            5 arboles de ejemplo

###### docs/                Documento de diseno orientado a objetos





### Ejemplos incluidos



###### arbol\_animales.txt, arbol\_comidas.txt, arbol\_deportes.txt, arbol\_transportes.txt y arbol\_objetos.txt.





#### Autor



###### Santiago Sanchez Gonzalez

