# Iber "corre" también en GNU/Linux

## ¿Como? 
1. Descargar versión de GiD para GNU/Linux;
2. De la versión de Windows copiar el directorio IBER.gid al directorio problemtypes de GiD;
3. Iniciar o cargar un modelo de IBER;
4. Instalar wine para ejecutar algunos ejecutable hechos para Windows. 

## ¿Que funciona y que no funciona?
La carga de datos del problema funciona bien, pero todas las opciones del menú que son ejecutables obviamente se deben hacer a mano (vía wine).

¿Puedo correr el modelo con los datos cargados desde Windows en GNU/Linux?. Si, el ejecutable se llama iber.exe y esta en el direcotrio _**IBER.gid/codes**_. 

Desde alguna consola de GNU/Linux te mueves al proyecto de Iber que deseas correr, allí hay un archivo -entre varios otros- que se llama _**Iber_Problemdata.dat**_, parado en es directorio ejecuta:
``` bash 
wine ../IBER.gid/codes/iber.exe Iber_Problemdata.dat
```
Para saber el avance del modelo puedes ver el archivo process.rep. Por ejemplo, desde otra consola (en el directorio del proyecto de Iber) ejecuta:
``` bash 
tail -f proceso.rep 
```
    
