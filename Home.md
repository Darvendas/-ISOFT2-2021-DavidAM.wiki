## Wiki del proyecto de ISO2 2020-2021
# Empresa realizadora: ARC
El desarrollo del proyecto se encargó a la empresa ARC, compuesta por un solo trabajador que tiene muchas ganas de aprender y desarrollar sus capacidades en dicho proyecto, también se ha de tener en cuenta al supervisor del mismo, el cual asesorara al trabajor para poder terminar el desarrollo del proyecto, y entregarlo a su máximo rendimiento el día esperado. 
El trabajo se va a realizar utilizando la nomenclatura "PUD", se tendrá el asesoramiento del supervisor en todo momento. Para seguir esta metodología, y debido a la situación epidémica actual, dichos trabajadores realizarán el proyecto con la ayuda de un repositorio en Github y coordinándose a través de reuniones realizadas en Teams, aunque al ser un proyecto de una sola persona estas sesiones solo seran con el supervisor

# Plan de Gestión de la Configuración
 - Los requisitos son aprobados por el único miembro del proyecto con ayuda del supervisor (realizado en la Fase de Inicio).
 - Como solo existe un trabajador no se va mencionar nombres en la tabla de planificación, pero si que se va a indicar la tabla en la Fase de Inicio.
 - Al no contar con mas miembro no se necesitara de ningún jefe de proyecto.
 - Se utilizará Semantic Versioning tanto para las versiones de los componentes como para la del sistema global.

# Fase de Inicio

## PUD:

Al analizar el enunciado se ha encontrado los siguientes componentes a desarrollar:


- **CDU 1, Pedidos online y offline**: Se deberá poder ver que turnos, tanto de comida como cena, están reservados o disponibles para cada una de las (3) mesas, poder reservar uno de estos turnos y asignar un camarero, cancelar una reserva si su estado no cambia a "ocupada" pasados 20 minutos desde la hora de reserva, y almacenar el tiempo que cada mesa se encuentra en cada uno de los estados especificados.

- **CDU 2, Pago del Pastel**: El programa deberá almacenar un historial de los productos pedidos por cada mesa, permitir imprimir este historial, y permitir al camarero gestionar los estados de las mesas (previamente mencionado en CDU 2).

- **CDU 5, Estadísticas Útiles*: El programa deberá realizar automáticamente estadísticas respectivas a:
 
  - Tiempo medio de toma de comandas 
  - Tiempo medio de preparación de las comidas
  - Tiempo medio de entrega de la nota
  - Tiempo medio de preparación para que quede la mesa libre
  
Estas estadísticas deberán ser prorrateadas según en número de personas en cada mesa, y clasificarse según restaurante y ciudad.

