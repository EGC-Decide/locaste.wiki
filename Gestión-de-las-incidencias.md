# Incidencias

## Categorías
Las categorías de las incidencias que se usarán son las que vienen por defecto en GitHub, estas son:
* bug: La incidencia describe un fallo de programación en el software.
* duplicate: Ya existe otra incidencia que describe los mismo que ésta.
* enhancement: Una solicitud de mejora en el software.
* good first issue: Esta incidencia es idónea para un desarrollador del equipo junior, o con menor experiencia en el software.
* help wanted: Esta incidencia describe una petición de ayuda.
* invalid: Esta incidencia es incorrecta, refleja una petición que no tiene sentido.
* question: Esta incidencia describe una pregunta a responder para el equipo de desarrollo.
* wontfix: Esta incidencia no tiene solución posible. Se emplea cuando se describe como incidencia un comportamiento que parece ser defectuoso, pero que en realidad es una funcionalidad. También se puede emplear para una incidencia que describe un problema, para la que no existe solución posible. Hay que tener una buena razón para etiquetar una incidencia de esta manera.

Además, se han añadido etiquetas para marcar qué subsistema está encargado de la incidencia, por lo tanto existen las siguientes:
* auth: subsistema de autenticación.
* cabin: subsistema de cabina de votación.
* census: subsistema de censo.
* display: subsistema de visualización.
* postproc: subsistema de post-procesado de votos.
* voting: subsistema de votación.

## Prioridades
Los tipos de prioridades que existen son los siguientes:
critical: máxima prioridad lo que requiere que se solucione de inmediato.
high: requiere que se solucione en el periodo de tiempo de uno a tres días.
neutral: requiere que se solucione en un periodo de tiempo de tres a siete días.
low: no se requiere un tiempo de solución específico y es posible ni siquiera solucionarlo.

## Roles
Los roles relacionados (participants en GitHub) con la gestión de incidencias y sus diferentes funciones son los siguientes:
Dueño de la incidencia (asignee en GitHub): quién encuentra el problema (o propone una mejora) y decide crear una incidencia para su solución, junto con el informe y la prioridad de esta.
Encargado de la incidencia: quien gestiona la solución de la incidencia y actualiza el estado de esta.
Revisor de la incidencia: quien revisa el trabajo realizado por el encargado y da el visto bueno (puede ser una o varias personas).

## Estados
Una incidencia puede pasar por diferentes estados, los cuales se representan en GitHub como tableros. Aquí se exponen cada uno de ellos y qué significan:
* To Do: la incidencia ha sido creada por el dueño. En este estado la incidencia puede ser cambiada de prioridad o categoría.
* WIP (work in progress): el encargado de la incidencia ha aceptado esta y ha empezado a tratarla.
* In Review: el encargado ha solucionado el problema relacionado con la incidencia, y el revisor ha comenzado a revisar la solución .
* Done: el revisor ha dado el visto bueno sobre la solución llevada a cabo por el encargado, y se da por terminada la incidencia (se asignan a un commit).

## Proceso de gestión de incidencias
Cuando se produzca una incidencia es necesario que el dueño de la misma elabore una descripción (según el contexto de esta puede ser más o menos extenso), dé prioridad y categoría para que el encargado valore (entre otras cosas verá si la prioridad y categoría son coherentes). En base a esta valoración el susodicho decidirá si: denegar el cambio necesario para gestionar la incidencia (cambia su categoría a invalid o a duplicate), pedir más información (si fuera necesario porque el informe aportado es falto en detalle) o directamente pasar la gestión de la misma (cambia su estado a To Do).

Una vez la incidencia ha pasado a estar To Do el encargado valorará cuando comenzar la implementación de la solución en base al resto de trabajo que tenga y la prioridad de la incidencia (que él haya valorado y haya puesto en consenso con el dueño). Una vez comience cambiará el estado de la incidencia a WIP y una vez termine (cambiará el estado a In Review) consultará con el revisor y este dará el visto bueno, cambiando el estado a Done. Si el revisor no da el visto bueno simplemente no se hace el cambio de estado a Done.

## Estructura
_<Title>_

_Start date: <date>_

_Description: <description>_

_<Comments if necessary>_


## Bugs
Cuando se produzca un bug, como es obvio, hay que generar la incidencia pertinente, en esta se debe especificar con la etiqueta correspondiente que se trata de un bug. Además, es necesario que el informe relacionado con esta incidencia siga un formato que permita una buena reproducción y análisis del bug. El formato sugerido es el siguiente:

### Pasos que reproducen el problema:
1. _x_
1. _y_
1. _z_  
   .  
   .  
   .

_Salida esperada. Salida real:_

_Versiones y sistema operativo que se usa:_

_Información adicional:_

