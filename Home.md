## Wiki del proyecto de ISO2 2020-2021
# Empresa realizadora: ARC
El desarrollo del proyecto se encargó a la empresa ARC, compuesta por un solo trabajador que tiene muchas ganas de aprender y desarrollar sus capacidades en dicho proyecto, también se ha de tener en cuenta al supervisor del mismo, el cual asesorara al trabajor para poder terminar el desarrollo del proyecto, y entregarlo a su máximo rendimiento el día esperado. 
El trabajo se va a realizar utilizando la nomenclatura "PUD", se tendrá el asesoramiento del supervisor en todo momento. Para seguir esta metodología, y debido a la situación epidémica actual, dichos trabajadores realizarán el proyecto con la ayuda de un repositorio en Github y coordinándose a través de reuniones realizadas en Teams, aunque al ser un proyecto de una sola persona estas sesiones solo seran con el supervisor.
Es necesario comentar que el repositorio donde se almacenan las imágenes será un servidor de "Discord.com"

# Plan de Gestión de la Configuración
 - Los requisitos son aprobados por el único miembro del proyecto con ayuda del supervisor (realizado en la Fase de Inicio).
 - Como solo existe un trabajador no se va mencionar nombres en la tabla de planificación, pero si que se va a indicar la tabla en la Fase de Inicio.
 - Al no contar con mas miembro no se necesitara de ningún jefe de proyecto.
 - Se utilizará Semantic Versioning tanto para las versiones de los componentes como para la del sistema global.

# Fase de Inicio

## PUD:

Al analizar el enunciado se ha encontrado los siguientes componentes a desarrollar:


- **CDU 1, Pedidos online y offline**: Se deberá poder ver todos los pedidos realizados por los clientes, ya sea que los han realizado de manera online, usando la pagina web, o offline por medio del teléfono o en la propia tienda, los pedidos se irán modificando segun sea necesario. Dentro de los estados posibles tendremos encuenta que:
   - El usuario puede contactar con la tienda para cancelar el pedido
   - Si el cliente no recoge su pedido en una semana (168 horas) después de pedir dicho producto, este será automáticamente cancelado
   - Cuando un producto para a "Listos para recoger", este manda una notificación al cliente para que pueda recogerlo.

- **CDU 2, Pago del Pastel**: El programa deberá almacenar un historial de los productos pedidos en las tiendas de la compañía, se debe de realizar el tramite monetario adecuado del producto con el usuario, y después se ha de entrabar como resultado un recibo que contenga; la información del usuario, la tienda, la fecha y el dinero

- **CDU 5, Estadísticas Útiles*: El programa deberá realizar automáticamente estadísticas respectivas a:
 
  - Tiempo medio de toma de comandas 
  - Tiempo medio de preparación de las comidas
  - Tiempo medio de entrega de la nota
  - Tiempo medio de preparación para que quede la mesa libre
  
Estas estadísticas deberán de tener en cuenta si son de un local en concreto o todos.
## Arquitectura del sistema
Sistema monolítico compuesto por múltiples componentes, sin interfaces gráficas de usuario (línea de texto). Cada componente cumplirá con los requisitos especificados en el anterior apartado. Para minimizar la carga del único empleado se eliminara cualquier conexión a una base de datos MySQL.

## Planificación tentativa y costes
El trabajador le pagaran 10€/h, 8 horas al día, y 4 días a la semana, con un total 132 horas mensuales, o 1320€/mes.

![](https://cdn.discordapp.com/attachments/696741102098579515/852925563375321088/unknown.png)

Coste total: 5920 Euros
Horas trabajadas: 114 horas
Finalización del proyecto (fecha prevista): 11/06/2021

# Fase de Elaboración

Se realizaron todos los diagramas de los CDU para el 30/05/2021. En la fase de elaboración la realización de los módulos CDU1, CDU2 y finalmente el CDU3, se tendrá que tener en cuenta que no se puede proceder al modulo dos sin terminar el uno, y no se realizara el tres sin tener el dos. Esta realización incluirá la implementación completa de estos CDU, y se fabricaran una serie de pruebas para verificar que estos funcionan bien antes de pasar a los siguientes, usando el testing propuesto por el inspector. El testing  se dará mediante oráculos generados por JUnit, complementándolos en caso necesario, y serán realizadas por el equipo opuesto al que desarrollo el CDU.

El CDU1 fue completado el 02/06/2021 con la adición de las pruebas, salvo cambios menores.
El CDU2 fue completado el 03/06/2021 con la adición de las pruebas.
El CDU3 fue completado el 04/06/2021 con la adición de las pruebas dando por finalizada la fase de elaboración.

# Fase de Construcción
Todas las actividades relativas a la construcción terminaron el día 07/06/2021

# Fase de Transición

- Plan de pruebas: Las pruebas se han definido creando clases JUnit. Se han evaluado todos los métodos posibles para intentar alcanzar la cobertura exigida (75%). Esta cobertura es fácilmente alcanzable por nuestro proyecto, pero como se puede ver en los reportes, debido a la clase "Order" la cual utiliza escáneres, solo se llaga a la cobertura del 70%. Sin tenerla encuentra la cobertura es de aproximadamente 90%. 
os informes fueron obtenidos con los plugins que se indicaron: Jacoco y Surefire.

Con respecto al informe, los casos de prueba:
## Reports CDU1: 

![](https://media.discordapp.net/attachments/696741102098579515/852933219640016896/unknown.png)

## Reports CDU2: 

![](https://media.discordapp.net/attachments/696741102098579515/852932859832696883/unknown.png)

## Reports CDU3: 

![](https://media.discordapp.net/attachments/696741102098579515/852933856818102312/unknown.png)

## Fase de mantenimiento

Debido a la falta de tiempo, no se va a realizar el mantenimiento, pero si se va a proponer un plan que podría haber guiado el proceso. 

Partiendo de que el programa parece funcionar,  se considerarían los errores y defectos detectados por la herramienta y se crearía un plan para resolverlos; por ejemplo, la pareja encargada de la elaboración de cada CDU sería la encargada de arreglar los defectos detectados en el mismo, y dentro del proceso el plan sería solventar los defectos mas graves primero, mientras que los que sean relativos a buenas prácticas / estándares (errores que no comprometen tanto el sistema) serían los últimos. Estos cambios habrían sido previamente evaluados por el equipo para estudiar su viabilidad. y no por ello menos importante, se recomiendo realizarlo en un grupo formado de mas de dos personas. 
