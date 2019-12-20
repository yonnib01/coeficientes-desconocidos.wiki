Es una colección de funciones de estilo de comando que hacen que matplotlib funcione como MATLAB. Cada pyplotfunción realiza algún cambio en una figura: por ejemplo, crea una figura, crea un área de trazado en una figura, traza algunas líneas en un área de trazado, decora el trazado con etiquetas, etc.

En matplotlib.pyplot varios estados se conservan a través de las llamadas a funciones, de modo que realiza un seguimiento de cosas como la figura actual y el área de trazado, y las funciones de trazado se dirigen a los ejes actuales (tenga en cuenta que los "ejes" aquí y en la mayoría de los lugares de la documentación se refieren a los ejes parte de una figura y no el término matemático estricto para más de un eje).

> ## Nota
> la API de pyplot es generalmente menos flexible que la API orientada a objetos. La mayoría de las llamadas a funciones que 
>  ve aquí también se pueden llamar como métodos desde un Axesobjeto. Recomendamos navegar por los tutoriales y ejemplos    > para ver cómo funciona esto.

Generar visualizaciones con pyplot es muy rápido:

>import matplotlib.pyplot as plt  
>plt.plot([1, 2, 3, 4])  
>plt.ylabel('some numbers')  
>plt.show()
 
![](https://matplotlib.org/3.1.1/_images/sphx_glr_pyplot_001.png)