# ChatGPT respondiendo a cuestiones sobre este proyecto

En este apartado se van a realizar preguntas para crear el esquema del proyecto:

Se plantea generar una matriz de mapa de bits, donde cada punto en el mapa va a corresponder con un color de una paleta de colores que representará la distancia entre la superficie y el centro de la esfera.

**Se usa Blender para crear una esfera y registrar los puntos de cada arco:**
1. Crear una esfera en Blender utilizando la herramienta "Add > Mesh > UV Sphere"
2. Crear un plano vacío en Blender utilizando la herramienta "Add > Mesh > Plane"
3. Crear un material en Blender utilizando la paleta de 8 bits de colores RGB ordenados progresivamente
4. Utilizar un script en Python que se integra con Blender para calcular la distancia entre cada punto del arco en la superficie de la esfera y la distancia de ese punto hasta el centro de la esfera.

` import bpy`

 `def calculate_distance(point_on_sphere, sphere_center):`
     `distance = (point_on_sphere - sphere_center).length`
    `return distance`

5. Utilizar esa distancia para determinar el color correspondiente de cada punto del arco en el material

* Calcular la distancia entre el punto del arco y el centro de la esfera utilizando la función anterior.
* Utilizar una función para normalizar la distancia, es decir, ajustarla al rango de 0 a 1.
* Utilizar la distancia normalizada para determinar el color correspondiente en la paleta de 8 bits de colores RGB ordenados progresivamente. Por ejemplo, si la distancia normalizada es 0.5, el color correspondiente sería el cuarto tono de la paleta (el tono de color intermedio entre el primer tono Rojo y el último tono Verde).

6. Utilizar un script en Python que se integra con Blender para dibujar cada fila del arco en el plano, siguiendo el orden especificado

`import bpy`

`def draw_arc(north_pole, south_pole, east_center, west_center):`
    `num_arcs = 100`
    `for i in range(num_arcs):`
        `# Calcular la posición del punto actual en el arco`
        `point_on_arc = calculate_point_on_arc(north_pole, south_pole, east_center, i / num_arcs)`
        `# Dibujar el punto en el plano utilizando la función de Blender`
        `bpy.ops.mesh.primitive_uv_sphere_add(location=point_on_arc)`


7. Colocar un objeto 3D dentro de la esfera y utilizar un script en Python que se integra con Blender para registrar los colores correspondientes al impacto de las distancias entre la superficie de la esfera y la superficie del objeto en su interior.

