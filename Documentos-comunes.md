## Metodología de la configuración

### Estándares de código

Se pretende que la utilización y seguimiento de estos estándares lleven a una mejor mantenibilidad y rendimiento del código:
 
1. Peer review:  
Cada cambio que se haga en el software debe ser revisado primero con un compañero mediante una pull request, antes de hacer el merge con los cambios. 
 
2. Notación código fuente: 
Se utilizará la notación camelCase, que consiste en poner en mayúsculas el primer carácter de cada palabra, a excepción de la primera (p.e camelCase, mapInfo)..
 
3. Uso prohibido de palabras reservadas para nombrar variables:
Por ejemplo, Integer, Private... 
 
4. Evitar variables innecesarias:
Solo ocupan espacio en la memoria y provocan confusión a la hora de leer el código. 
 
5. Evitar repetir código:
Para que el código sea más limpio. 
 
6. Hacer pruebas:
Por cada cambio que se haga debe hacerse pruebas para comprobar que funciona y detectar fallos. 

7. Hacer uso de indentación del código:
Para que el código sea más fácil de leer

8. Inglés como idioma de código único:
Para que el código sea más fácil de leer

### Política de los mensajes de commit

Principalmente, a la hora de realizar los commits hemos llevado a cabo las buenas prácticas que hemos aprendido a lo largo de cursar el grado.
Cuando un proyecto crece, es necesario que existan ciertas reglas para que el historial sea legible. Para que el historial de commits se vea claro y podamos darle significado a los commits, añadimos un prefijo y una descripción, de la siguiente manera:
 tipo-de-commit: descripción

Los tipos de commits que hemos creído conveniente incluir en el proyecto serían:
feat: Una nueva característica para el usuario.
fix: Arregla un bug que afecta al usuario.
build: Cambios en el sistema de build, tareas de despliegue, instalación o progreso de alguna tarea que debe ser subido o se quiere tener subido.
docs: Cambios en la documentación.
refactor: Refactorización del código como cambios de nombre de variables o funciones.
style: Cambios de formato, tabulaciones, espacios o puntos y coma, etc; no afectan al usuario.
test: Añade tests o refactoriza uno existente.

Además, estos commits se han realizado en inglés en su amplia mayoría, como una forma de estandarizarlos en relación al primer elemento antes mencionado, que se redacta en inglés.

Los mensajes están descritos de forma imperativa, para no dar lugar a dudas en cuanto al momento en el que se han realizado los commits. Por ejemplo:

feat: add new search feature

Por último, el título del mensaje no debe sobrepasar en más de 50 caracteres y no se debe añadir punto final.

## Plantilla de issues

Las issues deberán seguir el siguiente formato:
“Mensaje” + etiqueta.

Este “mensaje” deberá tener relación con la etiqueta que lleve asociada la issue. Además, ese “mensaje” será una breve descripción de lo que se pretenda conseguir con dicha issue, esto quiere decir que si dicha issue tiene una finalidad de generar una nueva implementación, el “mensaje” debe describir muy brevemente de qué trata dicha implementación; como ejemplo se puede tomar la siguiente issue: “Creación de la vista x” - “enhancement”, esta issue está asociada a la etiqueta “enhancement”, utilizadas para referirse a la implementación de alguna nueva funcionalidad, y su mensaje tiene que ver con la creación de una vista, por lo tanto, la issue de ejemplo está solicitando la implementación de una vista llamada “x” que no está creada todavía.
En caso de que se necesite, se pueden añadir descripciones a la issues.

Nota: Las issues pueden estar asociadas a uno o a varios miembros de uno o varios equipos.
Nota: Las etiquetas están definidas tanto en github como en el acta de la reunión 5 del equipo decide-part-osuna-2.