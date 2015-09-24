En instancias nuevas de Yo Quiero Saber o si quiere agregar una nueva elección a un sitio existente, siga este proceso. 

En el caso de que su sitio cubra elecciones primarias y generales, refíerase al artículo [[Elecciones primarias y generales]]

# Proceso de carga de datos
1. Cree las áreas en /admin/popolo/area/

    Un area es una region geográfica electoral, definida en: http://www.popoloproject.com/specs/area.html

    Cargue "area" en el campo content-type y el nombre del área en el campo "name". También revise si el área de la elección varía con el tiempo, puede cargar fechas de inicio y finalización, pero esto generalmente no es necesario.

1. Cree la elección

    Cada elección que vaya a cubrir en su sitio debe crearla en /admin/elections/election/

    Y debe asociarla al área creada en el punto anterior.

    Pronto podrá asignar una fecha a cada elección.

1. Cargue categorias de pregunta 

    Esto puede hacerlo en la página de la elección o accediendo a /admin/elections/questioncategory/

    Las categorías de pregunta son los temas generales o grupos de preguntas, como por ejemplo: educación, salud, vivienda, seguridad, etc.

    El "Name" de cada categoría puede tener entre 1 y 4 palabras.

1. Cargue preguntas. 

    Cada pregunta es algo específico de un tema de actualidad.

    Esto puede hacerlo desde la página de categorías de pregunta o accediendo a /admin/elections/topic/

    Ej: ¿Crees que el aborto debe ser legal?

    El "label" de cada pregunta puede tener entre 5 y 10 palabras.

1. Cargue positions 

    Acceda a la página de cada pregunta o a /admin/election/topic/

    Cada pregunta tiene 4 positions posibles. Cada position tiene un answer_value de 0 a 3, esto se usa para calcular el puntaje en el juego. 0 = si, 1 = sipero, 2 = nopero, 3 = no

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

    Acceda a /admin/election/candidate/ y cree una entrada para cada candidato de la elección.

    Verá que cada candidato tiene TakenPositions para cada pregunta, deberá seleccionar la posición que toma ante cada asunto. 

2. Cargue fuentes para cada TakenPosition. 

    Acceda a /admin/election/takenposition/

    Las fuentes son el enlace de donde conseguiste cada takenposition

    Por ejemplo si el candidato X dijo en el periódico que apoya el aborto, entonces el taken position debe   tener como fuente el enlace a la nota del periódico.

    Si el candidato contestó un cuestionario que le enviaste, entonces podrías poner el enlace al cuestionario    respondido como fuente.
