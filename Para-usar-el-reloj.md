# Para usar el reloj

Depende de JQuery 1.9+ (con versiones anteriores debiera funcionar, pero no lo he probado)
y TweenMax (descargar de www.greensock.com)

Este plugin lo que hace es emular el look y comportamiento de los relojes como el que aparece en "El día de la Marmota" (Groundhog Day) o el reloj de Lost o el típico que muestran en las películas en los aeropuertos.

Básicamente lo que hace es crear tantos carácteres (letras) necesites en un div contenedor y cambia si es que el input cambia. Simple ¿no?

El mismo js tiene comentarios al final para que pruebes las opciones que tiene.


Creada por su servidor, su amigable y guapo vecino el Formidable Señor Landaes.
si quieres contactarme:
	donaire.luis@gmail.com
	@luisinlandaes

	UPDATES:
	22 enero 2016
	El 'css' lo integré dentro del mismo objeto Reloj, es decir ahora tiene valores por defecto que se pueden cambiar en tiempo de ejecución de la siguiente forma:
		var obj = {}; // <-- este objeto puede recibir los siguientes parámetros: fontSize, paddingTop, height, width, fixForCenter, marginTop, marginLeft, marginRight, marginBottom, backgroundColor, backgroundColorLuz, backgroundColorSombra, border, borderColor, borderRadiusInner, borderRadiusOuter, shadow, color, altoLineaMedio, fontSizeCharacterSpecial, fixForCenterSpecial, widthSpecial, escalaNumFinales, arrImg, abaImg.

		Reloj.doStyle(obj,"#container");

	Reemplacé el evento por un callback a una función mejor.


	20 enero 2016
	Eliminé todas las referencias explícitas del tipo: Reloj.nombreFuncion, por this.nombreFuncion dentro del mismo objeto.

	25 nov 2015:
	En el caso del reloj en cuenta regresiva, hice que despachara un evento cuando termina. (DEPRECADO, ya no existe)
