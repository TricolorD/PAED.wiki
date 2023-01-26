Welcome to the PAED wiki!

Este proyecto genera un render a partir de las directrices de una escena, igual que sucede en una escena 3D convencional.

En PAED se parte de una esfera que contiene un objeto en su interior.
El objeto es registrado por todos los puntos que recorren la superficie de la esfera y generan de esta manera una matriz de datos que vana permitir volver a dibujar el objeto desde el ángulo requerido, simplemente modificando el punto de vista o rotación de la esfera para visualizar los puntos de medida correspondientes a este.

# Esfera de cuatro polos a plano de matriz.

![image](https://user-images.githubusercontent.com/41463645/214924794-560da2fd-3d74-47d2-9058-bdd479e65a86.png)

En esta esfera podemos ver cómo quedan los arcos de una esfera al ser estirados, se dibuja una matriz para cada hemisferio o una sola matriz que contenga ambos.

## Esfera y planos de equivalencia.

![image](https://user-images.githubusercontent.com/41463645/214925531-56a9ae31-99e7-4d22-a1e3-b122959a4a15.png)

En esta imagen se representan arcos con 4 secciones de medida, mostrando los recorridos de las medidas.
A la izquierda se observa el polo Sur a la izquierda, rotado 90 grados. Los puntos nacen desde el polo Sur y rodean a la esfera. 

En el dibujo de la derecha se puede apreciar cómo se han creado dos planos que representan ambos hemisferios.

Se puede crear un sólo plano que recorra la superficie de la esfera, registrando arcos desde el Polo Norte hasta el Polo Sur, comenzando por el arco que cruza por el Polo Este y finalizando en el arco anterior al primero, de esta forma se crea una matriz que dejaría el polo Oeste en el centro horizontal, El polo Norte estaría representado por la primera línea del plano, ya que todos los arcos nacen del mismo punto y todos los arcos se registran de izquierda a derecha, dejando el Polo Sur en la parte inferior del plano, ocupando toda la línea inferior pues todos los arcos mueren en este punto.