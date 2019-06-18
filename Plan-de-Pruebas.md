### _**Plan de Pruebas**_

_**circuitería**_ 

**1.**  Dibujo preliminar de las pistas
primeramente se dibujaron las pistas para buscar la forma más óptima de colocar los componentes en la placa de cobre.
-lo primero en probarse fue la `fotocelda`,posteriormente se soldó la sección de las luces, cuyo funcionamiento fue comprobado.


**2.** La siguiente sección de la tarjeta era para el `puente H` y algunas `resistencias`, en esta parte si se dieron algunos problemas por una mala conexión entre el holder y el puente H, ya que estos no estaban haciendo contacto. A pesar de este inconveniente, al notar esto en el momento, se midió la continuidad en cada pista del puente H. Posteriormente se deshicieron algunas soldaduras, se cambió de puente H pensando que alguno de estos era el problema; pero al colocarle directamente los jumpers este volvió a funcionar.


**3.** Una vez hecha la programación se hicieron las pruebas respectivas para el manejo de la tarjeta (control del carro) desde la interfaz gráfica, se dieron algunos inconvenientes pero nada significativo, hasta el momento dos problemas que han afectado el flujo del proyecto fueron el guardado de datos en variables globales de la batería y de la fotocelda. Esto a causa de que al enviar el comando no se estaba dando ningún _return_. Por esto mismo se necesitó realizar variadas pruebas y búsqueda de soluciones.

_**Programación**_

**1.** Para el `Test Drive` se hizo una programación piloto la cual conectaba los comandos que entendía el archivo `.ino` y que este enviaba. Se probó en el circuito utilizado en el proyecto II para saber como iniciar la parte gráfica de control y luego aplicarla a la placa con el mismo circuito.
