Una de las herramientas que nos ayudó en la elaboración de este programa fue QT Designer. 
que junto con la Liberia [pyqt5](https://github.com/yonnib01/coeficientes-desconocidos/wiki/PytQ5) hacen en conjunto la realización de programas visuales 
de calculo científico mucho mas fácil y dinámico.

El programa se puede descargar muy facilmente del la pagina oficial 
[https://build-system.fman.io/qt-designer-download](https://build-system.fman.io/qt-designer-download)

***
### Cómo utilizar PyQt5 designer

Abre el archivo designer.exe y verás un cuadro de diálogo que te pregunta acerca de la plantilla de formulario que deseas utilizar.

![](https://likegeeks.com/wp-content/uploads/2018/09/01-PyQt5-tutorial-PyQt5-Designer.png)

Hay cinco plantillas disponibles:

* Cuadro de diálogo con botones en la parte inferior: crea un formulario con los botones Aceptar y Cancelar en la parte inferior derecha del formulario.
* Cuadro de diálogo con botones a la derecha: crea un formulario con los botones Aceptar y Cancelar en la parte superior derecha del formulario.
* Cuadro de diálogo sin botones: crea un formulario en blanco.
* Ventana principal: crea una ventana con una barra de menús y una barra de herramientas, la cual se hereda de QMainWindow.
* Widget: crea un widget que se hereda de la clase QWidget, a diferencia de las plantillas de diálogos que se heredan de la clase QDialog.

***

### Crear una ventana simple
Para este ejemplo, solo pondremos un botón que imprima "¡Hola Mundo!" cuando se presiona en la ventana; pronto trabajaremos con un ejemplo más amplio cuando lo básico esté fuera del camino.

Primero, haga que su ventana sea un poco más pequeña haciendo clic y arrastrando la parte inferior derecha de la ventana (o cualquier parte del borde) para cambiar el tamaño como lo haría en cualquier otra ventana. Ahora busque el widget "Botón pulsador" en la sección Botones (a la izquierda) y arrástrelo a la ventana en cualquier lugar. Puede hacer doble clic en el botón ahora para cambiar el nombre del texto en él; configúrelo en "Imprimir mensaje".

Es posible que ahora desee cambiar el tamaño del botón, para hacer esto, haga clic en el botón hasta que haya cuadrados azules en cada una de sus esquinas y bordes. Use estos cuadrados azules para cambiar el tamaño del botón al tamaño que desee.

![](https://nitratine.net/post-assets/python-guis-with-pyqt/print-message-ui-blue-buttons.png)

antes de conectar botones se debe convertir el [archivo ui a py](https://github.com/yonnib01/coeficientes-desconocidos/wiki/Convertir-.ui-a-.py)

### Ejecutar la salida y conectar el botón
Ahora que tiene el archivo .py que contiene el código ui, ábralo en IDLE o en cualquier IDE que use. Su código debería verse así:

![](https://nitratine.net/post-assets/python-guis-with-pyqt/ui-code-1.png)