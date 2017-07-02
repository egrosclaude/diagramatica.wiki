# Diagramatica
Me quedé pensando en cómo viabilizar el ofrecimiento de Miriam, al cual ahora se sumó el Tano, como conejillo de Indias para cooperar hacia un beta de la metodología catrasca de las presentaciones. Socializo algunas cosas alrededor de esto para que queden en alguna parte.

Los ejemplos referenciados más adelante se pueden ver en http://egrosclaude.github.io/IC2017

## Forma de uso
Clonar el repositorio dummy http://github.com/egrosclaude/NOMBRE


## Puntos fuertes de la metodología
- Tecnología básica HTML ofrece posibilidad de enlaces a material externo, incrustación de animaciones, video, audio, interactividad y virtualmente cualquier cosa. 
- Especialmente la capacidad de actividades interactivas me parece el rasgo superador respecto del PDF, el video y Powerpoint o similares
    - Ejemplos de interactividad 
         - https://egrosclaude.github.io/IC2017/SistemasDeNumeraci%C3%B3n.html#/2
         - https://egrosclaude.github.io/IC2017/SistemasDeNumeraci%C3%B3n.html#/28
         - https://egrosclaude.github.io/IC2017/SistemasOperativos.html#/41
- Reúne texto y presentación en un solo documento. Pulsando "V" se intercambia modo apunte/modo presentación. Aprovecha la tendencia de los alumnos a leer sólo las transparencias, poniendo la totalidad del texto en el único material que aparentemente consideran digno de estudiar.
- Dos mecanismos para soportar accesibilidad para disminuidos visuales. 
    - Por un lado es MUY FACIL agregar audio grabado del natural y reproducirlo automáticamente, con lo cual rápidamente se produce una clase en formato video. 
    - Por otro lado, HTML5 ofrece voces y locución automática en principio muy buenas, pero la característica:
        - es bastante nueva, 
        - parece inestable, 
        - la cobertura de los browsers es parcial
        - mi experimentación con esto es limitada. 
      Así que es un área para avanzar cuidadosamente y ver qué pasa.
    - Ejemplos de audio 
          - https://egrosclaude.github.io/IC2017/SistemasDeC%C3%B3mputo.html - audio grabado
          - https://egrosclaude.github.io/IC2017/Software.html - audio sintético
- Producción de apuntes facilitada por la organización de las clases. Un script extrae y reorganiza el texto de cada presentación en un PDF apunte. 
- Programabilidad de todo. Al partir de un formato de texto se puede escriptear la generación de los slides, las animaciones, las actividades interactivas, incluir simulaciones programáticas de lo que venga, etc. 
    - Ejemplos de programabilidad
         - https://egrosclaude.github.io/IC2017/TextoYMultimedia.html#/19 y siguiente

## Áreas por donde creo que hay que empezar por mejorar

- Lo que está se puede usar como está pero sería mejor empaquetarlo con reglas o sugerencias claras para a) bajarlo e instalarlo b) generar diferentes proyectos cada docente c) editar las presentaciones d) transmitir y tratar problemas. Por el momento se trata de que yo clono el reveal.js original, le copio encima plugins y aditamentos varios, y empiezo a toquetear sin mucho método.
- Yo edito con el vi pelado. Aquellos docentes menos machos que yo necesitarían un mecanismo más cómodo para editar y producir. Pienso que sigue siendo el formato básico de texto el mejor vehículo pero estaría bueno contar con algún lenguaje de mayor nivel que evite todo lo posible el HTML pero lo permita como alternativa.
- Creo que lo que se necesita es alguno que sepa Javascript pero en serio

El emprendimiento cuenta con el guiño de la oficina de Accesibilidad, que me propuso (justo cuando iba a abrir la boca para pedirlo) poner unos pesos para pagar a alguien que le metiera desarrollo.

Después vi que existe un tal grupo Euclides que podría meter cuchara: http://euclides.uncoma.edu.ar/


## TODOs

- Estudiar costo/beneficio de un [plugin de Markdown diferente](https://www.npmjs.com/browse/keyword/markdown-it-plugin)