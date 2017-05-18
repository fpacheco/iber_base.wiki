# Datos de entrada
## Vértices, triángulos, etc.
En el directorio del proyecto que estas utilizando hay un archivo que se llama _**IBER2D.dat**_.

En el encabezado que se llama MATRIU aparecen:
```
mercedes_largo
100 86400 400 0 0.45 0.01 0 0 0   0 
MATRIU
   6228
ID_Vertice_1 ID_Vertice_2 ID_Vertice_3 ID_Vertice_1 MANNING ID_CELDA
```

Mas abajo, en ese mismo archivo en el ecabezado VERTEX aparecen los vértices de la malla:
```
...
Otros datos de MATRIU mas arriba
...
VERTEXS
   3754
X Y Z ID_VERTICE
```

# Datos de salida
Lo modelado va a archivos _***.rep**_ del directorio del proyecto que estás utilizando.
Esos archivos tiene el paso del tiempo y luego una matriz de datos. _**Por ahora no se el orden!.**_ 