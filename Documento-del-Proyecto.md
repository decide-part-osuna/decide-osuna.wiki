<html><body>
<!--StartFragment--><h1>Apartados del documento</h1>
<p>El documento del proyecto tendrá (al menos) que sintetizar los siguientes apartados:</p>
<h3><a id="user-content-indicadores-del-proyecto" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#indicadores-del-proyecto"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Indicadores del proyecto para decide-part-osuna-1</h3>

Nos hemos apoyado en un módulo llamado git-fame para obtener las características, recopilando lo siguiente:
Total commits: 152
Total ctimes: 382
Total files: 256
Total loc: 11896
| Author                  |   loc |   coms |   fils |  distribution   |
|:------------------------|------:|-------:|-------:|:----------------|
| pabsanper               |  9990 |     29 |    184 | 84.0/19.1/71.9  |
| antsermen               |   826 |     29 |     18 | 6.9/19.1/ 7.0   |
| alvarok999              |   684 |     13 |     27 | 5.7/ 8.6/10.5   |
| andvarbay               |   329 |     20 |     14 | 2.8/13.2/ 5.5   |

Pablo Santos Pérez realizó el historial de commits, es por eso que aparece tantas líneas de código. Teniendo en cuenta que en el primer commits se añadieron 8293, el compañero Pablo habría realizado 1697 LoC.



Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento
-- | -- | -- | -- | -- | -- | --
Gómez Nieto, Álvaro| 65 | 13 | 684 | 9 | 6 | Implementado importar y exportar censos, crear preguntas de sí y no y ordenar votaciones con un frontend. Los test cubren voting y census. Además de la implementación en Docker
López Serrano, José María| 0 | 0 | 0 | 0 | 0 | Abandono de la asignatura
Paradas Borrego, Álvaro|0 | 0 | 0 | 0 | 0 | Abandono de la asignatura
Sabugueiro Troya, David| 0 | 0 | 0 | 0 | 0 | Abandono de la asignatura
Santos Pérez, Pablo| 75 | 29 | 1697 | 19 | 16 | Implementado filtrado en censo, añadir varias preguntas en votación, correo al terminar votaciones. De los test implementados 6 han sido modificaciones de test existentes, el resto han sido test creados en voting, census y visualizer. Además de la implementación en Vagrant.
TOTAL | 140 | 42 | 2381 | 28 | 22 | Implementado importar y exportar censos, crear preguntas de sí y no, ordenar votaciones con un frontend, filtrado en censo, añadir varias preguntas en votación, correo al terminar votaciones. Además de coberturas de test en census, voting y visualizer. Además de la implementación en Docker y Vagrant

<h3><a id="user-content-indicadores-del-proyecto" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#indicadores-del-proyecto"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Indicadores del proyecto para decide-part-osuna-2</h3>

Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento
-- | -- | -- | -- | -- | -- | --
Arias Expósito, José Ramón| 0 | 0 | 0 | 0 | 0 | Abandono de la asignatura
Enríquez Díaz, Daniel| 0 | 0 | 0 | 0 | 0 | Abandono de la asignatura
García García, María del Carmen|0 | 0 | 0 | 0 | 0 | Abandono de la asignatura
Serrano Mena, Antonio Roberto| 67 | 29 | 826 | 13 | 20 | Implementado Registro
Talero Frías, Juan Manuel| 0 | 0 | 0 | 0 | 0 | Abandono de la asignatura
Vargas Bayón, Andrés| 64 | 20 | 329 | 13 | 21 | Implementado Login y Oauth con Google
TOTAL | 131 | 49 | 1155 | 26 | 41 | Implementados Registro, Login y Oauth con Google

<ul>
<li>Horas: número de horas empleadas en el proyecto</li>
<li>Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos</li>
<li>LoC (líneas de código): solo contar las líneas producidas por el 
equipo y no las que ya existían o las que se producen al incluir código 
de terceros</li>
<li>Test: solo contar los test realizados por el equipo nuevos</li>
<li>Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo</li>
<li>Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto</li>
</ul>
<h3><a id="user-content-integración-con-otros-equipos" class="anchor" aria-hidden="true" href="https://github.com/EGCETSII/Entregables/wiki/Documento-del-proyecto#integración-con-otros-equipos"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></h3><h3>Integración con otros equipos</h3>
<p>Equipos con los que se ha integrado y los motivos por lo que lo ha hecho y lugar en el que se ha dado la integración:</p>
<ul>
<li>
decide-part-osuna-1: cambios en censo (importar y exportar, filtrar) y en votaciones (diferentes preguntas en una votación, correo al terminar la votación, preguntas de sí y no, ordenar votaciones por parámetros y frontend de votaciones).
</li>
<li>
decide-part-osuna-2: cambios en autenticación (iniciar sesión con Google, página de inicio, autenticación con OAuth, registro de usuarios, nuevo inicio de sesión).
</li>
</ul>

# Resumen ejecutivo

La plataforma de voto electrónico educativo "Decide-Osuna" es una herramienta diseñada para facilitar la toma de decisiones en el ámbito educativo. Esta plataforma permite, en este caso, a profesores y estudiantes realizar votaciones en línea de manera segura y confiable, lo que puede ser útil en una amplia variedad de contextos.

Una de las principales ventajas de Decide-Osuna es su interfaz de usuario amigable, que está diseñada de manera sencilla y fácil de usar. Esto permite que cualquier persona, independientemente de sus conocimientos técnicos, pueda participar en las votaciones con facilidad. Además, la plataforma utiliza medidas de seguridad avanzadas para garantizar la privacidad y la integridad de los datos de los usuarios y de las votaciones.

Otra ventaja de Decide-Osuna es su capacidad de integración con otras herramientas y servicios, como correo electrónico o integración con Google. Esto permite que la plataforma sea utilizada en el contexto de trabajo o en la vida cotidiana de manera más sencilla y conveniente. Además, la plataforma ofrece una amplia variedad de opciones de configuración y personalización, como la posibilidad de establecer límites para las votaciones, sobre quién tiene permiso de votar y en qué momentos debe hacerlo.

En resumen, Decide-Osuna es una solución de voto electrónico eficiente y fiable que puede ayudar a profesores y estudiantes a tomar decisiones de manera rápida y sencilla en el ámbito educativo. Su interfaz de usuario amigable y sus medidas de seguridad avanzadas la convierten en una opción atractiva para cualquier organización o comunidad que desee utilizarla. Además, su capacidad de integración con otras herramientas y servicios y su amplia variedad de opciones de configuración y personalización la hacen muy versátil y adaptable a las necesidades de cada usuario.

## Descripción del sistema

Decide es un sistema de votación electrónica que permite votar de esta forma, en lugar de hacerlo manual en una urna física. Desde el punto de vista funcional, incluye las siguientes características:

* Autenticación de votantes. Se debe verificar que un votante tiene autoridad para participar en la votación.
* Opciones de voto. Dentro de las votaciones, se presentan las diferentes opciones que esta ofrece.
* Registro de votos. Se deben almacenar los votos de una forma segura para su posterior procesado.
* Informe de resultados. Se deben mostrar los resultados de cada una de las votaciones.

Respecto a la arquitectura, Decide cuenta de los siguientes subsistemas o módulos:
* Autenticación. En una votación debemos autenticar a los votantes y asegurarnos de que no se vota más de una vez o de que el votante puede votar en esa votación. Para ello debemos autenticar a la persona y esta autenticación ha de ser segura, de tal forma que se reduzca la posibilidad de fraude, suplantación de identidad, etc.
* Censo. Una parte importante de una votación es el censo, que es el grupo de personas que pueden votar en una votación. Gestionar el censo es una tarea importante a la hora de definir una votación y de controlar quién ha votado y quién no. El censo está relacionado con la autenticación, pero no es lo mismo, el censo es la autorización para votar en una votación en concreto, es decir, puede estar autorizado a entrar en el sistema a través de la autenticación, pero puede que no tengas autorización para votar en una determinada votación.
* Votaciones. Una votación puede definir una o varias preguntas, con diferente número de opciones y diferentes configuraciones. Puede ser voto simple, ordenación de una lista de opciones, elección múltiple, etc.
* Cabina de votación. Interfaz para votar. Este subsistema se encarga de mostrar la interfaz de voto de una votación en concreto, permitiendo al votante votar de la forma más sencilla posible.
* Almacenamiento de votos. Los votos se almacenan cifrados en una base de datos, donde tenemos la relación directa de votante y voto. No se puede saber la intención de voto porque el voto estará cifrado en la base de datos, pero sí tendremos la información de quién ha votado y quién no.
* Recuento. Subsistema que se encarga de la parte criptográfica de una votación. La mixnet es una red de ordenadores que generarán una clave compartida para cifrar los votos. De esta manera sólo se podrá descifrar un voto cuando todas las autoridades se pongan de acuerdo, a la hora de hacer el recuento.
* Post-procesado. Una vez realizado el recuento, tenemos una lista de números, este subsistema se encarga de traducir esa lista de números a un resultado coherente con el tipo de votación. Este subsistema también es el encargado de aplicar diferentes reglas a los resultados, por ejemplo, aplicar reglas de paridad, ley d'Hondt, etc.
* Visualización. Este subsistema es el encargado de recoger los datos obtenidos tras el post procesado y pintarlos de una manera gráfica y entendible, generando gráficas y tablas. También se encargará de generar los diferentes informes necesarios de estos resultados, ya sea en formato web, pdf, texto plano, etc.

	Nuestro grupo, decide-part-osuna-1, con dos integrantes, hemos realizado los siguientes cambios.
* Censo 
   * Importar censo desde Excel
   * Exportar censo a diferentes formatos.
   * Filtrar censos según distintos parámetros.
* Votaciones
   * Añadir varias preguntas a una misma votación.
   * Votaciones de sí y no.
   * Correo al terminar las votaciones.
   * Ordenar votaciones según sus atributos.
   * Front-end de votaciones.
        
  Nuestro grupo, decide-part-osuna-2, con dos integrantes, hemos realizado los siguientes cambios.
* Autenticación
   * Nuevo inicio de sesión que muestra errores.
   * Registro e inicio de sesión con Google usando Oauth.
   * Nuevo registro con validadores.
   * Tests de carga de inicio de sesión y registro.

## Visión global del proceso de desarrollo

El proceso de desarrollo comenzó en la primera reunión con el reparto de tareas, acordando los subsistemas en los que queríamos trabajar. Tras esto y ver las propuestas de mejora dadas en la wiki de la asignatura, a cada miembro del equipo se le asignó una tarea. Tras esto, se crearon las issues en el tablero del repositorio del grupo, y se le asignó acorde al previo acuerdo. Si hubo alguna incidencia, se guarda en el registro de incidencias de la carpeta de Google Drive. Una vez resuelta la tarea, se desplaza a la columna "Done", y se cierra la issue.

Como ejemplo de proceso de desarrollo, vamos a ver la creación de una pregunta de sí/no. Después de la reunión para el reparto de tareas, se le asigna a un miembro la tarea de definir votaciones de sí y no, y se le asigna una issue con este objetivo. Para trabajar en ella sube sus cambios a una rama (esta rama tiene como nombre su uvus), hasta que el proceso esté completo. Para esta tarea, hay que cambiar el modelo de Votación, y darle un campo booleano que indique si la pregunta es de sí y no. Si este campo está marcado como True, se crean dos opciones de voto, una con sí y otra con no. También, se le hace su test correspondiente para comprobar que funciona, y se suben todos los cambios a su rama. Posteriormente, el autor de estos cambios solicita una Pull Request a la rama del grupo, que la aceptará el otro miembro del grupo y comprobará su correcta ejecución. 

Con respecto a las herramientas usadas, se utiliza GitHub como control de cambios y para la logística de issues. Como editor de código hemos usado todos los integrantes Visual Studio Code. Hemos utilizado GitHub Actions también para la integración contínua. Para el despliegue contínuo, se utiliza CleverCloud. Como despliegue en local, se utiliza el entorno virtual de Python, así como Docker para contenedores y Vagrant para máquinas virtuales. Para medir la calidad del código hemos elegido Codacy. Para la base de datos hemos utilizado postgres. Por úlitmo, para las pruebas de vista hemos utilizado Selenium, para las de carga Locust y para las unitarias hemos utilizado el framework de pruebas de Django.

## Entorno de desarrollo 

Para nuestro proyecto, hemos utilizado un entorno virtual de python, que se crea con el comando python3.8 -m venv <nombre>. Cada miembro del grupo tiene su entorno virtual en local. Para acceder a este entorno, se utiliza nombre/bin/activate. Una vez dentro de este entorno, hay que instalar el paquete de requisitos ubicado en la carpeta principal del proyecto, llamado requirements.txt, en el que se encuentran todas las dependencias que hacen funcionar al sistema completo. Para instalarlas, se ejecuta “pip install -r requirements.txt”, e indicará que todos los requisitos se han instalado correctamente. 

Tras esto tendremos que crearnos nuestra base de datos con postgres:
   1. sudo su - postgres
   2. psql -c "create user decide with password 'decide'"
   3. psql -c "create database decide owner decide"

Entramos en la carpeta del proyecto (cd decide) y realizamos la primera migración para preparar la base de datos que utilizaremos:
    ./manage.py migrate

Por último, ya podremos ejecutar el módulos o módulos seleccionados en la configuración de la siguiente manera:
    ./manage.py runserver


## Ejercicio de propuesta de cambio

Para proponer un cambio atendiendo a nuestro documento de gestión de incidencias, habría que crear una issue con la etiqueta change y como nombre el cambio a realizar. Si procediera, se puede introducir una descripción ampliando los detalles del cambio.

Como propuesta de cambio se podría añadir más campos al registro de usuario. Antes que nada se tendría que abrir una issue en GitHub con el formato: “<Mensaje> + etiqueta” (según la metodología de la configuración de nuestro proyecto), concretamente para esta propuesta la issue sería “Añadir campos adicionales al registro de usuario” etiquetada como “Change” y se asignaría una persona en concreto para la realización de dicha issue. A continuación, la persona encargada tendría que irse a alguna de sus ramas personales para comenzar con la elaboración de la solución. Una vez estando en la rama correcta, habría que irse a la clase “AbstractUser” (la que gestiona los usuarios) y añadir nuevos atributos a la clase siguiendo el siguiente patrón: “<nombreDelAtributo> = models.<tipoDelAtributo>(_(‘nombreDelAtributo’), <restricciones/propiedades>)” [tipoDelAtributo podría ser “CharField” si el atributo es un String (texto), o “BooleanField” si el atributo es Booleano (verdadero o falso) entre otros; y las restricciones/propiedades pueden ser max_length (para establecer una longitud máxima) o blank (si puede estar vacío o no) por poner algunos ejemplos]. Una vez añadidos los atributos deseados a dicha clase, habría que irse a la vista del registro “RegisterView.html” de la carpeta “templates/authentication” del módulo “authentication” de la carpeta “decide”. En esta vista se añadirían los campos del formulario que se quieran siguiendo el formato “<div class="col-md-6"><label class="labels"><”nombreDelCampo”></label><input type="text" name=<"nombreDelAtributo"> class="form-control"></div>”. Nótese que el nombre del atributo en la base de datos no tiene por qué coincidir con el que se le ponga al campo del formulario. Una vez terminado el formulario, habría que irse a “views.py” dentro del módulo “authentication” de la carpeta “decide” y acceder a la clase “RegisterView” para proceder con la validación de los campos del formulario (si fuese necesario) y añadirlos al usuario siguiendo el patrón: “... <nombreDelAtributo> = ‘’” … “ if postData.get(‘<nombreDelAtributo>’): nombreDelAtributo = postData.get(‘<nombreDelAtributo>’)“ … “try: … if <nombreDelAtributo> != ‘’: user.<nombreDelAtributo> = <nombreDelAtributo>”. Ese .get de “postData” nos sirve para recibir el valor del campo en cuestión introducido por el usuario (si es que se introduzco algo). Una vez completados estos pasos habría que subir los cambios a la rama personal. Nosotros estamos utilizando VisualStudio Code para el manejo del código, así que abriendo una terminal y escribiendo la siguiente secuencia de comandos, se tendría terminada la issue: “git add .” (pasa todos los cambios a stage), “git commit -m “Change: Añadidos nuevos campos al registro de usuario”” y “git push”. Además, la persona tendría que irse a GitHub ahora para abrir una pull request con los cambios seleccionando como rama destino su rama develop (la rama develop de su grupo, que puede ser decide-part-osuna-1 o decide-part-osuna-2) y su rama personal como rama origen y asignar a otra persona como revisor de la pull request. El revisor debe bajarse a local los cambios y comprobar que la issue está realmente completada, y en caso de que sí, aceptará la pull request y se mergearan los cambios correspondientes.
Nota: la política de commits se encuentra en la parte de “Documentos comunes” -> “Metodología de la configuración”.


## Conclusiones y trabajo futuro

Como conclusión, ambos grupos queremos destacar que la realización de este trabajo nos ha brindado la oportunidad de conocer herramientas como Docker, Github Actions, Vagrant, Ansible... que nos han parecido muy útiles y estamos seguros que usaremos en el futuro. Además, la definición de plantillas para commits y para incidencias nos ha resultado cómoda para tener una guía fija que respetar. El abandono de la asignatura por parte de la mayoría de los miembros de ambos equipos nos ha ayudado para reforzar la comunicación entre la pareja de cada grupo pero nos ha dificultado llegar a completar las tareas que se repartieron inicialmente.
Quedan como mejoras pendientes para añadir en otros años las funcionalidades de los integrantes de ambos grupos que han abandonado la asignatura, es decir: autenticación con LDAP externo, autenticación con redes sociales, creación de API para usuarios...

## Referencias

https://github.com/EGCETSII/decide/blob/master/doc/subsistemas.md
