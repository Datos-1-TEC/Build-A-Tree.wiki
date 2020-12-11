# Descripción de las estructuras de datos desarrolladas
Es importante recalcar que cada árbol tiene una lista simplemente enlazada en la cual se guardan los valores del cada árbol.

**AVL:** Es un árbol binario, se encarga de buscar por medio de rotaciones que el árbol esté balanceado(-1 < factor de balance < 1)  

**Splay Tree:** Es un árbol binario, pero reacomoda de tal forma en que los nodos reutilizados queden en una posición en la que sea más fácil su acceso. A este tipo de árbol no le importa quedar balanceado y por medio de rotaciones hace que el nodo llegue a la raíz.

**BST: ** Es la forma de árbol binario más simple, en este árbol el nodo izquierdo es menor que su padre y el nodo derecho es mayor. No hay reordenamiento. 

**B Tree: ** Es un árbol multipropósito, cada nodo además de tener sus propios hijos, están ordenados de forma ascendente. Si hay un nodo que excede su capacidad, lo subdivide. 

Además que todos los árboles que se usaron en este proyecto cumplen con la función de almacenar los valores de los tokens que un jugador capta durante un reto.