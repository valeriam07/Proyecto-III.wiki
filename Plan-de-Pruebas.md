### _**Plan de Pruebas**_

_**circuitería**_ 

**1.**  Dibujo preliminar de las pistas
primeramente se dibujaron las pistas para buscar la forma más óptima de colocar los componentes en la placa de cobre.
-lo primero en probarse fue la fotocelda,posteriormente se soldó la sección de las luces, las cuales fueron probadas.


**2.** La siguiente sección de la tarjeta era para el puente H y algunas resistencias, en esta parte si se dieron algunos problemas por una mala conexión entre el holder y el puente H, estos no estaban haciendo contacto, sin embargo al no darme cuenta el el momento, medí continuidad en cada pista del puente H, hice algunas desoldaduras, cambié de puente pensando que alguno de esos era el problemas, pero al colocarle directamente los jumpers este sirvió.


**3.** Una vez hecha la programación se hicieron las pruebas respectivas para el manejo de la tarjeta (control del carro) desde la interfaz gráfica, se dieron algunos inconvenientes pero nada serio, hasta el momento debemos solucionar dos partes, la de la fotocelda y la batería que están relacionadas con los mensages de entrada del Arduino al archivo en python, estas no retornan el resultado por el momento.



_**Programación**_

**1.** Para el Test Drive se hizo una programación piloto la cual conectaba los comandos que entedía el archivo .ino y que este enviaba y se probó en el circuito utilizado en el proyecto II para saber como iniciar la parte gráfica de control y luego aplicarla a la placa con el mismo circuito.
