# Con otro software de mallado
Puedo utilizar por ejemplo gmsh.

¿Como exporto los límites de mi dominio? Con el plugin de gmsh para QGis!.
¿Como redefino la malla en determinados sectores? Desde un archivo de texto abro el archivo _***.geo**_ exportado por el plugin y cambio por ejemplo:
```
IP = newp;
IL = newl;
IS = news;
ILL = newll;
Point(IP+0) = {402013.2117997716, 6321620.088399606, 0};
```
por: 

```
IP = newp;
IL = newl;
IS = news;
ILL = newll;
lc5 = 5;
Point(IP+0) = {402013.2117997716, 6321620.088399606, 0, lc5};
```
Con eso establezco valores de malla diferentes para sectores diferentes. 

¿Como guardo la malla generada?. Desde el menu de gmsh, en su formato nativo (gmsh).

¿Como agrego los valores de Z a la malla?. Con el utilitario de este proeycto.

¿Que hago con la malla generada?. Si la exporto com STL la puedo importar en GiD.

# Con GiD
Por ahora no lo sé.