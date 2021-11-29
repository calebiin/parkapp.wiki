## Acta Constitutiva del Proyecto:
* **Visión:** Implementar una Web App en donde los usuarios encargados puedan obtener ciertos datos sobre restaurantes, cafeterías, bares, karaokes u otras atracciones que cuente un Parque temático.
* **Objetivos:**
1. Implementar en el sistema un registro de las atracciones disponibles en el parque temático.
2. Implementar en el sistema un método de reservación en los distintos locales que conforman el parque.
3. Implementar un listado de todas las atracciones, cafeterías, museos, restaurantes, etc. Que se encuentren disponibles en el parque.
* **Alcance:** Esta aplicación se podría utilizar en el sector turístico como en hoteles, campamentos, parques de atracciones,  trenes y hasta en plazas comerciales. Para fines didácticos basaremos el desarrollo e implementación del proyecto en un parque de atracciones pero es ampliamente adaptable a los nichos previamente mencionados.
* **Alcance:** Esta aplicación se podría utilizar en el sector turístico como en hoteles, campamentos, parques de atracciones,  trenes y hasta en plazas comerciales. Para fines didácticos basaremos el desarrollo e implementación del proyecto en un parque de atracciones pero es ampliamente adaptable a los nichos previamente mencionados.
* **Entregables:** 

|    <br>Entregable         |    <br>Componentes                                                                      |    <br>Descripción                                                                                                                                                                               |
|---------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|    <br>REST               |    <br>Conexión a la BD,   Dect. Atracciones, Ejec. Notificaciones y Administración.    |    <br>Esta será el api   donde se utilizaran los métodos CRUB para poder interactuar y poblar la BD   con los datos necesarios.                                                                 |
|    <br>Base de   datos    |    <br>Tablas, Desarrollo   de la BD, Poblar BD, Atracciones, Registros Previos.        |    <br>La base de datos   será donde almacenaremos los datos de cada una de las atracciones que estarán   registradas en la aplicación.                                                          |
|    <br>Web App            |    <br>Conexión REST,   Atracciones, Notificaciones, Panel de control.                  |    <br>La aplicación   estará conectada a nuestra api que esta estará a la BD y así podrá   interactuar directamente con ellas para poder utilizar cualquiera de las   funciones disponibles.    |
* **Clientes:** 

|    <br>Entidades u   Organizaciones                	|    <br>Representantes                     	|
|----------------------------------------------------	|-------------------------------------------	|
|    <br>Facultad de   Ingeniería  Los Mochis UAS    	|    <br>Juan   Francisco Figueroa Pérez    	|
* **Stakeholders:** 

|    <br>Interesados                            	|    <br>Descripción                               	|
|-----------------------------------------------	|--------------------------------------------------	|
|    <br>Benox Inc.   (Benito Ortega Chávez)    	|    <br>Esta   interesado porque es el patrón.    	|
* **Roles:** 

|                   Rol                 |                          Nombre                         |     Empresa   u Organización    |     Asignado    |     Fecha de   Asignación    |
|:-------------------------------------:|:-------------------------------------------------------:|:-------------------------------:|:---------------:|:----------------------------:|
|     Sponsor                           |     Benito   Ortega.                                    |           Benox   Inc.          |        SI       |         01/Septiembre        |
|     Project   Manager                 |     Christopher   Ortega.                               |           Benox   Inc.          |        SI       |         01/Septiembre        |
|     Analyst and   Bussines Manager    |     Caleb   Núñez.                                      |           Benox   Inc.          |        Si       |         01/Septiembre        |
|     Quality   Manager                 |     Ramón   Lerma.                                      |           Benox   Inc.          |        Si       |         01/Septiembre        |
|     Developer                         |     Christopher   Ortega, Caleb Núñez & Ramón Lerma.    |           Benox   Inc.          |        Si       |         01/Septiembre        |
* **Responsabilidades:** 

|     Nombre                  |     Rol                                           |     Responsabilidades                                                                                                                                                                                                                                 |
|-----------------------------|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     Benito   Ortega         |     Sponsor                                       |     -Apoyar de manera económica a los participantes del   proyecto para sus gatos: transporte, hospedaje, comida, para estancia de la presentación del proyecto.     -Aportar el material requerido para llevar a cabo el desarrollo del proyecto.    |
|     Christopher   Ortega    |     Project   Manager, Developer.                 |     -Asesoría y capacitación.     -Administración del proyecto.     -Toma de decisiones en general.     -Participación en el desarrollo del proyecto.     -Respaldar información del proyecto.                                                        |
|     Caleb Núñez             |     Analyst and   Bussines Manager, Developer.    |     -Participar en el desarrollo del proyecto.     -Respaldar   información del proyecto.     -Encargado   del respaldo de la información y del proyecto.     -Presentación del proyecto.                                                             |
|     Ramón Lerma             |     Quality   Manager, Developer.                 |     -Participar en el desarrollo del proyecto.     -Respaldar información del proyecto.     -Encargado de la gestión de calidad del proyecto.                                                                                                         |
* **Estructura/Organigrama:** 

![Organigrama](https://cdn.discordapp.com/attachments/853006878018764830/913556149918380092/unknown.png)

* **Enfoque:** 

|     Fase          	|     Descripción                                                                                                                                                                                                                	|
|-------------------	|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
|     Iniciación    	|     Primero planteamos   las ideas sobre el proyecto junto con sus límites y quienes conformaran el   equipo de trabajo y quien será el líder el mismo.                                                                        	|
|     Planeación    	|     Realizaremos un   cronograma de actividades con tareas y tiempos de entrega de avance   específico para asegurar que los cambios, añadidos y modificaciones se estén   llevando a cabo de manera correcta y coordinada.    	|
|     Ejecución     	|     Creación de la BD,   conexión y los sistemas de registro de las atracciones.                                                                                                                                               	|
|     Cierre        	|     Probar el sistema,   ver que se aplicó todo los estándares, verificar que funciona correctamente,   rehacer el más rápido posible los errores que se obtuvieron en las pruebas,   revisar con el tutor.                    	|
* **Plan de Implementación:** 

![Plan de implementacion](https://media.discordapp.net/attachments/853006878018764830/914672555783249980/unknown.png?width=825&height=473)

* **Hitos:** 

|     Hitos              |     Fechas           |     Descripción                                                                                                                                                                                                              |
|------------------------|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|     Base de   Datos    |     7/Sep-18/Oct     |     En este entregable   estará realizada la base de datos junto con sus respectivas tablas,   funciones, vistas y estarán pobladas de datos dichas tablas.                                                                  |
|     REST               |     18/Oct-13/Nov    |     En este entregable   estará realizada la  API que nos   permitirá interactuar con la base de datos mediante la Web App.                                                                                                  |
|     Web App            |     13/Nov-6/Dic     |     En este entregable   ya estará en función nuestra App y estará conectada a los dos entregables   pasados que son el de la base de datos y el del web servicies que le darán   integridad a los datos de los usuarios.    |
* **Dependencias:** 

|    <br>Dependencias           |                                            |                        |                |                                 |
|-------------------------------|--------------------------------------------|------------------------|----------------|---------------------------------|
|    <br>Servicios   básicos    |    <br>Comunicaciones   e investigación    |    <br>Programación    |    <br>Alto    |    <br>07/09/2021-13/12/2021    |
* **Plan de Recursos:** 

|     Roles   principales    |     Fecha   de inicio    |     Fecha   final    |     % del tiempo    |
|:--------------------------:|:------------------------:|:--------------------:|:-------------------:|
|           Sponsor          |         07/09/2021       |       13/12/2021     |         100%        |
|           Manager          |         10/09/2021       |       13/12/2021     |         100%        |
|          Developer         |         12/09/2021       |       07/12/2021     |          80%        |
|           Quality          |         12/09/2021       |       10/12/2021     |          80%        |
|           Analyst          |         21/09/2021       |       10/12/2021     |          75%        |
|           Bussines         |         20/09/2021       |       14/12/2021     |          80%        |

* **Plan de Financiero:** 

|     Roles   principales    |     Fecha   de inicio    |     Fecha final    |
|----------------------------|--------------------------|--------------------|
|     Sponsor                |     07/09/2021           |     13/12/2021     |
|     Manager                |     10/09/2021           |     13/12/2021     |
|     Developer              |     12/09/2021           |     07/12/2021     |
|     Quality                |     12/09/2021           |     10/12/2021     |
|     Analyst                |     21/09/2021           |     10/12/2021     |
|     Bussines               |     20/09/2021           |     14/12/2021     |
* **Plan de Calidad:** 

|          Plan de Calidad         |                                                                                                                  |
|:--------------------------------:|------------------------------------------------------------------------------------------------------------------|
|        Gestión de   tiempo       |     Siguiendo el   cronograma del proyecto.                                                                      |
|        Gestión de   costos       |     Se gestionó   mediante el método de cocomo.                                                                  |
|        Gestión de   calidad      |     Siguiente a pie los   objetivos ya establecidos del proyecto para que se logre la calidad que se   desea.    |
|         Gestión de cambios       |     Estar preparando ante cualquier   cambio que se presente.                                                    |
|        Gestión de   riesgos      |     Presentar los riesgos   para tomar acciones preventivas y correctivas.                                       |
|        Gestión de problemas      |     Resolver los problemas que se   estén presente los más pronto posibles.                                      |
|        Gestión de   compras      |     Tener establecido   lo que se va adquirir al proyecto.                                                       |
|       Gestión de aceptación      |     Cumpliendo con los   puntos que el tutor desea en la entrega.                                                |
|     Gestión de comunicaciones    |     Siguiendo   la matriz de comunicaciones.                                                                     |
* **Criterios de Terminación:**
 
![Criterios](https://cdn.discordapp.com/attachments/853006878018764830/914672864261718026/unknown.png)

* **Riesgos:**

|                      Riesgos                    |     Probabilidad    |     Impacto    |                                                                  Acciones   necesarias                                                                |
|:-----------------------------------------------:|:-------------------:|:--------------:|:-----------------------------------------------------------------------------------------------------------------------------------------------------:|
|              Renuncia de   miembros             |         Media       |       Alto     |     Hablar con el   miembro y solucionar el problema del cual lo lleva a este acto.                                                                   |
|              Falta de   experiencia             |         Media       |       Alto     |     El miembro deberá   de realizar capacitaciones sobre esa herramienta o realizar otras actividades   del proyecto en el que tenga conocimiento.    |
|               Falta de   motivación             |         Baja        |      Medio     |     No me quiero ir   señor Stark.                                                                                                                    |
|     Enfermedad   de algún miembro del equipo    |         Baja        |      Medio     |     Dar al miembro   afectado descanso y reposo para una recuperación rápida.                                                                         |
|              Perdida de   respaldos             |         Baja        |       Alta     |     Hacer respaldos de   manera seguida al proyecto.                                                                                                  |
|              Falta de   comunicación            |         Media       |       Alta     |     Realizar reuniones   entre los miembros del equipo para comentar detalles del proyecto.                                                           |
|           Falla de   servicios básicos          |         Media       |       Alta     |     Comunicarse con la   compañía del servicio y tratar de encontrar solución.                                                                        |
* **Problemas:**

|     Problemas existentes     |     Base de efecto    |     Acciones necesarias                                                                                                                                 |
|------------------------------|-----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
|     Falta de comunicación    |          Medio        |     Realizar reuniones entre los miembros del equipo para comentar los detalles del proyecto.                                                           |
|     Falta de experiencia     |          Medio        |     Realizar investigaciones sobre la herramienta en el que se complica y seguir con otra parte del proyecto en donde sí se tenga el conocimiento.      |

 * **Diagrama de Clases:**
 
![Clases](https://media.discordapp.net/attachments/853006878018764830/914673014862381126/unknown.png?width=742&height=473)

