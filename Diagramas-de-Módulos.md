### _**Diagramas de Módulos**_


Para el proyecto III se utilizó el mismo módulo del circuito que con el proyecto II solo que con algunas variantes.
Para poder observar y sacar el porcentaje de la batería utilizamos la entrada `A0` tipo `ADC` del node-MCU como estaba en el circuito. Sin embargo usando las leyes de _Kirchoff_ logramos hacer una equivalencia entre 6 y 3.3 voltios agregando una `resistencia` (esta parte del diagrama está en la bitácora).


Respecto a los archivos utilizados anteriormente seguimos usando el `WifiClient` (programado por Santiago Gamboa Ramírez) para poder conectar el `node-MCU` y la interfaz gráfica con el servidor. A partir del `Telemetry` nos pudimos obtener un código base para poder manejar comandos en Arduino desde un archivo Python destinado a la interfaz.


Los `datasheets` fueron igualmente necesarios, al pasar el circuito a la placa perforada de cobre, no se soldaron directamente los componentes (solo los que son menos delicados) sino que se usaron `holders`. Al hacerlo se necesitó una retroalimentación de los circuitos integrados que se usaron en el proyecto.