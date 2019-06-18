### _**Diagramas de Módulos**_


Para el proyecto III se utilizó el mismo módulo del circuito que con el proyecti II solo que con algunas variantes.
Para poder observar y sacar el porcentage de la bateria utilizamos la entrada A0 tipo ADC del node como estaba en el circuito, sin embargo usando las leyes de Kirchoff logramos hacer una equivalencia entre 6 y 3.3 voltios agregando una resistencia (esta parte del diagrama esta en la bitácora).


Respecto a los archivos utilizados anteriormente seguimos usando el WifiClient (programado por Santiago Gamboa Ramírez) para poder conectar el nodeMCU y la interfaz gráfica con el servidor, con layuda del Telemetry nos pudimos basar para hacer nuestra interfaz.


Los datasheets fueron igualmente necesarios, al pasar el circuito a la placa perforada de cobre, no se soldaba directamente los componentes (solo los que son menos delicados) sino que se usaron holders, al hacerlo se necesito una retroalimentación de los circuitos integrados que se usaron en el proyecto.