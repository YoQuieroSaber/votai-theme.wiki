# Proceso de carga de datos
1. Cree las áreas en /admin/popolo/area/
    Un area es una region geográfica electoral, definida en: http://www.popoloproject.com/specs/area.html
    Cargue "area" en el campo content-type y el nombre del área en el campo "name". También revise si el área de la elección varía con el tiempo, puede cargar fechas de inicio y finalización, pero esto generalmente no es necesario.

1. Cargue categorias de pregunta 
    (son los grupos de preguntas, educación, salud, vivienda, seguridad)
    El "label" de cada categoría puede tener entre 1 y 4 palabras.

1. Cargue preguntas. cada pregunta es algo específico de un tema de actualidad.
    Ej: ¿Crees que el aborto debe ser legal?
    El "label" de cada pregunta puede tener entre 5 y 10 palabras.

1. Cargue positions 
    (respuestas posibles a cada pregunta). cada pregunta tiene 4 positions posibles. cada position tiene un   valor de 0 a 3, esto se usa para calcular el puntaje en el juego son 4: si, sipero, nopero, no
    * la primera, cuyo valor es 0, es totalmente afirmativa de la pregunta. 
        Ej: Si, el aborto debe ser legal, seguro y gratuito

    * la segunda es afirmativa pero con restricciones, valor 1.
        Ej: Si, pero sólo en casos de violación

    * la tercera es negativa pero con concesiones, valor 2
        Ej: No, sólo con la orden de un juez

    * la cuarta es negativa sin concesiones, valor 3
        ej: No, atenta contra el derecho a la vida

    El "label" de cada respuesta puede tener entre 5 y 10 palabras.


1. Cargue candidatos

    Verá que cada candidato tiene TakenPositions para cada pregunta, deberá seleccionar la posición que toma ante cada asunto. 

2. Cargue fuentes para cada TakenPosition. 
    las fuentes son el enlace de donde conseguiste cada takenposition
    por ejemplo si el candidato x dijo en el colombiano que apoya el aborto, entonces el taken position debe   tener como fuente el enlace a la nota del colombiano
    si el candidato contestó un cuestionario que le enviaste, entonces podrías poner el enlace al cuestionario    respondido como fuente
