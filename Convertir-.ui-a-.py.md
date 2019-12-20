Ahora que tenemos nuestro archivo .ui, podemos convertirlo en código Python para poder modificarlo y ejecutarlo.

Para hacer esto necesitamos ubicar pyuic5. pyuic5 convierte .ui a .py en un comando simple y se encuentra en la carpeta 'Scripts' en su distribución de Python. Si no sabe dónde está esto, ejecute lo siguiente:


> ##### importación  sys
> ##### import  os
> ##### de impresión  ( os . ruta . dirname ( sys . ejecutable ))

En esta carpeta verá algunos ejecutables para hacer que Python en el terminal sea más fácil, también debería poder ver un archivo llamado pyuic5.exe; Esto es lo que vamos a usar. Abra cmd y luego use el comando cd para llegar al directorio; por ejemplo ejecutaré cd C:\Python36\Scriptsen cmd. Ahora, si escribe pyuic5, debería recibir un pequeño mensaje de error que dice "Error: se debe especificar un archivo ui de entrada"; Esto es bueno, estamos en el lugar correcto.

Para convertir, ahora necesitamos pasar el archivo .ui que creamos antes y decidir un nombre de archivo y ubicación de salida.



> ##### $ pyuic5 mydesign.ui -o mydesign.py**


¡Sí! Se creó un nuevo archivo con el nombre mydesign.py. Ahora, importemos ese archivo para mostrar nuestra ventana.

Pyuic5 significa la versión 5 del convertidor de interfaz de usuario de Python.