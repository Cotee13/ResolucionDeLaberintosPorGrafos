# Resolución de Laberintos mediante Grafos en Java

## 1. Descripción del proyecto

Este proyecto fue desarrollado para la materia de Fundamentos de Computación III. Consiste en cargar laberintos desde archivos de texto, representarlos mediante grafos y encontrar caminos entre una entrada y una salida utilizando tres algoritmos: DFS, BFS y Dijkstra.

El programa permite observar la exploración paso a paso, visualizar el camino encontrado y comparar los resultados de los tres algoritmos.

## 2. Integrantes

- José Luis Bustamante
- Juan Pablo Lozano

**Fecha de entrega:** 28 de noviembre de 2026.

## 3. Herramientas y requisitos

- Lenguaje: Java
- Versión de Java: OpenJDK 21.0.13.1 LTS
- Editores utilizados: Visual Studio Code e IntelliJ IDEA
- Control de versiones: Git y GitHub
- Dependencias externas: Ninguna, utilizamos las bibliotecas estándar de Java.

Se necesita tener instalado el JDK y contar con acceso a una terminal para compilar y ejecutar el programa.

## 4. Formato de los laberintos

Los laberintos se almacenan en archivos `.txt`. Cada línea representa un renglón del laberinto y los espacios deben conservarse. Los laberintos pueden tener diferentes cantidades de filas y columnas.

**Caracteres permitidos:**

- `+`: esquina o intersección de paredes.
- `-`: pared horizontal.
- `|`: pared vertical.
- Espacio: posición transitable.
- `#`: posición transitable marcada originalmente.
- `E`: entrada del laberinto.
- `S`: salida del laberinto.

**Ejemplo:**

```text
+-------+
E       |
| +---+ |
|       S
+-------+
```

El programa puede identificar la entrada y la salida mediante los caracteres `E` y `S`. Si no aparecen, utiliza las dos posiciones transitables del perímetro.

También se validan los archivos para comprobar que puedan leerse, que no estén vacíos, que los renglones tengan la misma longitud y que contengan únicamente los caracteres permitidos.

Un laberinto sin solución también es válido, ya que los algoritmos se encargan de comprobar si existe un camino.

## 5. Representación del grafo

Para representar el laberinto utilizamos **listas ligadas de adyacencia**, ya que permiten almacenar los vecinos de cada vértice.

También utilizamos una `Hashtable<Integer, Vertice>` para administrar los vértices del grafo.

Cada posición transitable representa un vértice con un identificador único, una fila y una columna.

Las conexiones se realizan únicamente de manera horizontal o vertical, sin movimientos diagonales, y cada movimiento tiene un costo de 1.

## 6. Menú del programa

Al menú principal le agregamos las siguientes opciones:

1. Cargar laberinto.
2. Resolver laberinto con DFS.
3. Resolver laberinto con BFS.
4. Resolver laberinto con Dijkstra.
5. Mostrar las tres soluciones.
6. Salir.

La primera opción permite cargar un laberinto desde un archivo de texto, como se solicita en las instrucciones del proyecto.

Las opciones 2, 3 y 4 muestran la exploración paso a paso utilizando los algoritmos que se solicitaron para el trabajo.

La opción 5 presenta los resultados de los tres algoritmos sin animación, mostrando el laberinto con el camino encontrado, la cantidad de vértices visitados y la longitud en movimientos.

El menú se repite hasta que el usuario selecciona la opción 6 para salir.

## 7. Algoritmos utilizados

**DFS (Depth-First Search)**

Realiza una búsqueda en profundidad utilizando una pila. Explora los caminos disponibles y registra los predecesores para reconstruir una solución. No garantiza encontrar el camino mínimo.

**BFS (Breadth-First Search)**

Utiliza una cola para explorar el grafo por niveles. Como todos los movimientos cuestan 1, permite encontrar un camino de longitud mínima.

**Dijkstra**

Calcula las distancias acumuladas desde la entrada y selecciona el vértice pendiente con menor distancia. Actualiza los predecesores cuando encuentra un camino más corto.

Cuando existen vértices pendientes con la misma distancia, se utiliza el **identificador menor** como criterio de desempate.

En DFS y BFS se respeta el orden de exploración: arriba, derecha, abajo e izquierda.

Los tres algoritmos registran los vértices visitados y reconstruyen el camino final utilizando los predecesores. Si no existe solución, el programa muestra un mensaje indicándolo.

## 8. Visualización de resultados

El programa muestra la exploración del laberinto paso a paso, identificando las posiciones visitadas, el vértice actual y el camino final.

**Leyenda utilizada:**

- `E`: entrada.
- `S`: salida.
- `@`: vértice actual.
- `*`: camino final encontrado.
- `.`: posición explorada.
- `#`: posición transitable marcada originalmente.
- `+`: esquina o intersección de paredes.
- `-`: pared horizontal.
- `|`: pared vertical.
- Espacio: posición libre.

El visualizador permite avanzar entre los pasos presionando Enter y, al finalizar, muestra la cantidad de vértices visitados y la longitud del camino en movimientos.

La comparación de las tres soluciones se realiza sin animación, para poder observar los resultados de DFS, BFS y Dijkstra.

## 9. Compilación y ejecución

Abrir la terminal desde la carpeta principal del repositorio.

**Compilar:**

```bash
javac Laberinto/*.java
```

**Ejecutar:**

```bash
java Laberinto.Laberinto
```

Después, seleccionar una opción del menú.

Para cargar un laberinto, indicar la ruta del archivo correspondiente. Por ejemplo:

```text
laberinto1.txt
```

La ruta es relativa al directorio desde el que se ejecuta el programa. También es posible introducir una ruta completa si el usuario quiere probar otro laberinto que tenga guardado en su computadora.

Los archivos de ejemplo incluidos en el repositorio permiten probar diferentes situaciones, como laberintos sencillos, grandes y sin solución.

## 10. Responsabilidades de los integrantes

**Juan Pablo Lozano:**

- Lectura y validación de archivos de laberintos.
- Menú principal y selección de archivos.
- Implementación de las clases `Vertice`, `Vertices` y `Arcos`.
- Construcción inicial de la clase `Grafo` y sus conexiones.

**José Luis Bustamante:**

- Implementación de DFS.
- Implementación de BFS.
- Implementación de Dijkstra.
- Visualización de la exploración paso a paso.
- Comparación de los resultados de los tres algoritmos.

Ambos integrantes colaboramos utilizando GitHub, trabajando en ramas independientes y realizando commits para registrar nuestros avances. Después se integraron los cambios para probar el funcionamiento completo del programa.

## 11. Declaración de uso de inteligencia artificial

Durante el desarrollo del proyecto utilizamos inteligencia artificial como herramienta de apoyo para resolver dudas, orientarnos con algunas implementaciones y mejorar la organización del programa.

**Herramienta 1: ChatGPT**

- Empresa: OpenAI

Utilizamos ChatGPT para orientarnos en la implementación y revisión de los algoritmos DFS, BFS y Dijkstra, comprender mejor las estructuras utilizadas y organizar algunas partes del código.

También nos apoyamos en esta herramienta para desarrollar la visualización paso a paso, agregar leyendas y generar ejemplos de laberintos para las pruebas.

**Herramienta 2: Google Gemini**

- Empresa: Google

Utilizamos Gemini como apoyo para resolver dudas durante el desarrollo del proyecto y consultar algunas implementaciones relacionadas con la lectura de archivos y la estructura del programa.


## 12. Repositorio

El proyecto se desarrolló de forma colaborativa utilizando ramas independientes, commits y pull requests en GitHub.

**Repositorio:** https://github.com/Cotee13/ResolucionDeLaberintosPorGrafos


