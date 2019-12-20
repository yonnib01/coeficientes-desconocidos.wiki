QMessageBox es un cuadro de diálogo modal de uso común para mostrar algunos mensajes informativos y, opcionalmente, pedirle al usuario que responda haciendo clic en cualquiera de los botones estándar. Cada botón estándar tiene un título predefinido, un rol y devuelve un número hexadecimal predefinido.

## setIcon ()
Muestra el icono predefinido correspondiente a la gravedad del mensaje.

## setText ()
Establece el texto del mensaje principal que se mostrará
	
## setInformativeText ()
Muestra información adicional.

## setDetailText ()
El cuadro de diálogo muestra un botón Detalles. Este texto aparece al hacer clic en él
	
## setTitle ()
Muestra el título personalizado del cuadro de diálogo.

## setStandardButtons ()
Lista de botones estándar para mostrar. Cada botón está asociado con

* QMessageBox.Ok 0x00000400
* QMessageBox.Open 0x00002000
* QMessageBox.Save 0x00000800
* QMessageBox.Cancel 0x00400000
* QMessageBox.Close 0x00200000
* QMessageBox. Sí 0x00004000
* QMessageBox.No 0x00010000
* QMessageBox.Abort 0x00040000
* QMessageBox.Retry 0x00080000
* QMessageBox.Ignore 0x00100000

## setDefaultButton ()
Establece el botón como predeterminado. Emite la señal pulsada si se presiona Enter
	
## setEscapeButton ()
Establece el botón para que se trate como cliqueado si se presiona la tecla de escape

## setWindowTitle ()
Establecemos el título de la ventana con setWindowTitle(). El título se muestra en la barra de título.