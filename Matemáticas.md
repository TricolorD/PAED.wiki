Una esfera tridimensional se imprime dentro de un círculo, de esta forma podemos entender que todos los puntos del objeto que se encuentren dentro de la esfera, siempre van a formar parte de la impresión dentro del área de un círculo que represente al objeto de un Plano PAED.

La formulación matemática para describir el comportamiento del mapa cuando se quiere representar una rotación de la esfera de destino como input para imprimir los puntos del plano visibles según la posición que deben ocupar dentro del círculo de impresión 2D es:

* Utilizar una matriz de rotación para rotar los puntos en el espacio 3D según el ángulo de rotación especificado. Una matriz de rotación en 3 dimensiones se puede calcular utilizando las funciones trigonométricas para rotar los puntos en el eje X, Y y Z.
* Proyectar los puntos rotados en el espacio 3D al espacio 2D utilizando una matriz de proyección. La proyección se puede realizar a través de una perspectiva o una proyección ortográfica.
* Utilizar la posición 2D proyectada de cada punto para determinar si está dentro o fuera del círculo de impresión 2D.
En cuanto a si es necesario crear una librería para agilizar los cálculos necesarios en la impresión de puntos, es posible que sea útil si se están haciendo muchas operaciones matemáticas complejas y se requiere un alto rendimiento. Sin embargo, si el programa no está trabajando con un gran número de puntos o si no se requiere un rendimiento específico, no es necesario crear una librería específica.

Además, es cierto que una esfera 3D siempre va a ocupar el espacio interior de un círculo 2D, y el mapa de bits contiene la información de las distancias de cada punto de los arcos de la superficie de la esfera original. Sin embargo, es importante tener en cuenta que el mapa de bits solo contiene información sobre los puntos visibles, ya que los puntos no visibles son omitidos en el cálculo para determinar la posición de los puntos del mapa en el interior del círculo.

### El sistema requiere de varias partes.
1. la escena original en 3D.
   Esta escena va estar fomada por esferas y objetos 3D, de tal manera que los objetos 3D que se precisen, se inscribirán dentro de esferas.
2. El sistema de registro
   En este proceso se van a tomar todas las esferas de la escena como referencias. Cada esfera registrará la geometría del objeto en su interior, generando así los planos o matrices que contienen las geometrías.
3. Una esfera representa la escena. en esta escena se registran las posiciones de todas las esferas y estas tendrán una orientación de origen que posteriormente será modificada en función de la animación o punto de vista del observador.
4. Las mallas van a registrarse como matrices de texto, donde se registran las medidas a distintos puntos de la geometría 3D de cada objeto.
5. Cada geometría tendrá un plano UV, donde se agregará más información de la superficie. Reduciendo de esta manera el cálculo de mallas 3D. Los puntos de registro de la matriz van a servir de guía para modificar la colocación de la información UV y otro plano superpuesto al UV va a representar los distintos materiales.
Esto puede optimizarse registrando los detalles de la superficie en tonalidades RGB para sus detalles volúmen y en tonos Aplha para definir el tipo de material de cada píxel.
6. La asignación de materiales se consigue mediante la definición de áreas y enumeración de materiales previamente definidos. Cada material tiene un número de indizado con propiedades de color, elasticidad, viscosidad, grosor, translucencia, refractividad... Cada material definido será invocado por el tono Alpha del color en el mapa UV.
De esta forma, al ubicar un punto de la matriz en el lugar correcto, se va a contemplar su color final y propiedades de material para reaccionar en función a los puntos de su alrededor si son del mismo material o no y deformando el UV en relación a los puntos de la matriz de registro para representar el objeto 3D y sus detalles con la mayor fidelidad y menor uso de recursos.
Los materiales y la iluminación van a tener un tratamiento muy similar, llegando a generar propiedades que derivan en absorción o rebote de sonido, por lo tanto la luz y el sonido van a poder incidir sobre los materiales de los objetos y serán tratados de la misma forma.

Las esferas de 4 ejes van a servir para asignar un eje de coordenadas al plano matriz, de este modo se puede imprimir el objeto mapeado en el interior del círculo correspondiente en la orientación requerida, cuando el punto de vista lo determine. 