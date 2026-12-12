# 💻📖 hacker-laws

Leyes, Teorías, Principios y Patrones que los desarrolladores encontrarán útiles.

[traducciones](#translations):  [🇧🇷](./translations/pt-BR.md) [🇨🇳](https://github.com/nusr/hacker-laws-zh) [🇫🇷](./translations/fr.md) [🇮🇹](./translations/it-IT.md) [🇱🇻](./translations/lv.md) [🇰🇷](https://github.com/codeanddonuts/hacker-laws-kr) [🇷🇺](https://github.com/solarrust/hacker-laws) [🇹🇷](./translations/tr.md) [🇮🇩](./translations/id.md) [🇯🇵](./translations/jp.md) [🇵🇱](./translations/pl.md) [🇻🇳](./translations/vi.md)

¿Te gusta este proyecto? Por favor, considera [Esponsorizarme](https://github.com/sponsors/dwmkerr)!

---

<!-- vim-markdown-toc GFM -->

* [Introducción](#introduccion)
* [Leyes](#leyes)
    * [Principio 90–9–1 (Regla del 1%)](#principio-9091-regla-del-1)
    * [Regla 90–90](#regla-9090)
    * [Ley de Amdahl](#ley-de-amdahl)
    * [La Teoría de las Ventanas Rotas](#la-teoria-de-las-ventanas-rotas)
    * [Ley de Brooks](#ley-de-brooks)
    * [Teorema CAP (Teorema de Brewer)](#teorema-cap-teorema-de-brewer)
    * [Las Tres Leyes de Clarke](#las-tres-leyes-de-clarke)
    * [Ley de Conway](#ley-de-conway)
    * [Ley de Cunningham](#ley-de-cunningham)
    * [El Número de Dunbar](#el-numero-de-dunbar)
    * [El Efecto Dunning-Kruger](#el-efecto-dunning-kruger)
    * [La Ley de Fitts](#la-ley-de-fitts)
    * [Ley de Gall](#ley-de-gall)
    * [La Ley de Goodhart](#la-ley-de-goodhart)
    * [La Navaja de Hanlon](#la-navaja-de-hanlon)
    * [La Ley de Hick (Ley de Hick-Hyman)](#la-ley-de-hick-ley-de-hick-hyman)
    * [Ley de Hofstadter](#ley-de-hofstadter)
    * [Ley de Hutber](#ley-de-hutber)
    * [El Ciclo de Sobreexpectación y La Ley de Amara](#el-ciclo-de-sobreexpectacion-y-la-ley-de-amara)
    * [Ley de Hyrum (La Ley de las Interfaces Implícitas)](#ley-de-hyrum-la-ley-de-las-interfaces-implicitas)
    * [La Paradoja de Jevons](#la-paradoja-de-jevons)
    * [Entrada-Proceso-Salida (IPO)](#entrada-proceso-salida-ipo)
    * [La Ley de Kernighan](#la-ley-de-kernighan)
    * [La Ley de Koomey](#la-ley-de-koomey)
    * [La Ley de Linus](#la-ley-de-linus)
    * [Ley de Metcalfe](#ley-de-metcalfe)
    * [Ley de Moore](#ley-de-moore)
    * [Ley de Murphy / Ley de Sod](#ley-de-murphy--ley-de-sod)
    * [La Navaja de Occam](#la-navaja-de-occam)
    * [Ley de Parkinson](#ley-de-parkinson)
    * [Efecto de Optimización Prematura](#efecto-de-optimizacion-prematura)
    * [Ley de Putt](#ley-de-putt)
    * [La Ley de Reed](#la-ley-de-reed)
    * [La Amarga Lección (The Bitter Lesson)](#la-amarga-leccion-the-bitter-lesson)
    * [El Efecto Ringelmann](#el-efecto-ringelmann)
    * [Ley de Conservación de Complejidad (Ley de Tesler)](#ley-de-conservacion-de-complejidad-ley-de-tesler)
    * [La Ley de Deméter](#la-ley-de-demeter)
    * [Ley de las Abstracciones Permeables](#ley-de-las-abstracciones-permeables)
    * [La Ley del Instrumento](#la-ley-del-instrumento)
    * [Ley de la Trivialidad](#ley-de-la-trivialidad)
    * [Filosofía Unix](#filosofia-unix)
    * [La Regla del Scout](#la-regla-del-scout)
    * [El Efecto del Segundo Sistema](#el-efecto-del-segundo-sistema)
    * [El Modelo Spotify](#el-modelo-spotify)
    * [La Regla de las Dos Pizzas](#la-regla-de-las-dos-pizzas)
    * [La Ley de Twyman](#la-ley-de-twyman)
    * [Ley de Wadler](#ley-de-wadler)
    * [La Ley de Wheaton](#la-ley-de-wheaton)
* [Principios](#principios)
    * [Todos los Modelos Están Equivocados (Ley de George Box)](#todos-los-modelos-estan-equivocados-ley-de-george-box)
    * [La Valla de Chesterton (Chesterton's Fence)](#la-valla-de-chesterton-chestertons-fence)
    * [El Principio de Kerckhoffs](#el-principio-de-kerckhoffs)
    * [El Efecto del Mar Muerto](#el-efecto-del-mar-muerto)
    * [El Principio de Dilbert](#el-principio-de-dilbert)
    * [El Principio de Pareto (La Regla 80/20)](#el-principio-de-pareto-la-regla-8020)
    * [El Principio de Shirky](#el-principio-de-shirky)
    * [El Loro Estocástico (The Stochastic Parrot)](#el-loro-estocastico-the-stochastic-parrot)
    * [El Principio de Peter](#el-principio-de-peter)
    * [El Principio de Robustez (Ley de Postel)](#el-principio-de-robustez-ley-de-postel)
    * [SOLID](#solid)
    * [Principio de Responsabilidad Única](#principio-de-responsabilidad-unica)
    * [Principio de Abierto/Cerrado](#principio-de-abiertocerrado)
    * [Principio de Sustitución de Liskov](#principio-de-sustitucion-de-liskov)
    * [Principio de Segregación de Interfaces](#principio-de-segregacion-de-interfaces)
    * [Principio de Inversión de Dependencia](#principio-de-inversion-de-dependencia)
    * [Principio DRY](#principio-dry)
    * [Principio KISS](#principio-kiss)
    * [YAGNI](#yagni)
    * [Las Falacias de la Computación Distribuida](#las-falacias-de-la-computacion-distribuida)
    * [El Principio de la Mínima Sorpresa](#el-principio-de-la-minima-sorpresa)
* [Lista de Lectura](#lista-de-lectura)
* [Por Hacer](#por-hacer)

<!-- vim-markdown-toc -->

## Introducción

Hay montones de leyes que la gente discute cuando habla sobre desarrollo. Este repositorio es una referencia y un resumen de algunos de los más conocidos. Por favor, ¡comparte y sube tus PRs!

❗: Este repositorio contiene una explicación sobre algunas leyes, principios y patrones, pero no _defendemos_ ninguno de ellos. Si estos pueden ser aplicados o no siempre será materia de debate y muy dependiente de en qué estés trabajando.

## Leyes

¡Y aquí vamos!

### Principio 90–9–1 (Regla del 1%)

[Regla del 1% en Wikipedia (inglés)](https://en.wikipedia.org/wiki/1%25_rule_(Internet_culture))

El Principio 90-9-1 sugiere que dentro de una comunidad de internet, como un wiki, el 90% de los participantes solo consume contenido, el 9% edita o modifica contenido y el 1% de los participantes añade contenido.

Ejemplos del Mundo-Real:

- Un estudio de 2014 sobre cuatro redes sociales digitales de salud encontró que el 1% más activo creó el 73% de las publicaciones, el siguiente 9% representó de media alrededor del 25% y el 90% restante representó de media un 2% ([Referencia (en inglés)](https://www.jmir.org/2014/2/e33/))

Vea también:

- [El Principio de Pareto (La Regla 80/20)](#el-principio-de-pareto-la-regla-8020)

### Regla 90–90

[Regla 90-90 en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Ninety%E2%80%93ninety_rule)

> El primer 90 por ciento del código consume el primer 90 por ciento del tiempo de desarrollo. El 10 por ciento restante del código consume el otro 90 por ciento del tiempo de desarrollo.

Una reinterpretación irónica del [Principio de Pareto (o Regla 80-20)](#el-principio-de-pareto-la-regla-8020) que pone de relieve los retos reales de completar el trabajo de ingeniería. Este sentimiento también se hace eco en la [Ley de Hofstadter](#ley-de-hofstadter).

Vea también:

- [Ley de Hofstadter](#ley-de-hofstadter)
- [El Principio de Pareto (La Regla 80/20)](#el-principio-de-pareto-la-regla-8020)

### Ley de Amdahl

[Ley de Amdahl en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Amdahl)

> La ley de Amdahl se puede interpretar de manera más técnica, pero en términos simples, significa que es el algoritmo el que decide la mejora de velocidad, no el número de procesadores. Finalmente se llega a un momento que no se puede paralelizar más el algoritmo.

Mejor lo ilustramos con un ejemplo. Si un programa se compone de dos partes, la parte A debe ser ejecutada en un solo procesador y la parte B puede ser paralelizada, entonces vemos que agregamos múltiples procesadores al sistema en ejecución ese programa puede solo tener un beneficio limitado. Este puede potencialmente mejorar mucho la velocidad de la parte B - pero la velocidad de la parte A se mantendrá sin cambios.

El diagrama de abajo muestra algunos ejemplos de mejoras potenciales en velocidad:

![Diagram: Amdahl's Law](./images/amdahls-law.svg)

*(Imagen de Referencia: Por Daniels220 en Wikipedia, Creative Commons Attribution-Share Alike 3.0 Unported, https://en.wikipedia.org/wiki/File:AmdahlsLaw.svg)*

Como podemos ver, incluso un programa el cual es un 50% paralelizable se beneficiará muy poco más allá de 10 unidades de procesamiento, mientras que un programa el cual es 95% paralelizable todavía puede alcanzar mejoras significativas de velocidad con más de mil unidades de procesamiento.

A medida que la [Ley de Moore](#ley-de-moore) se ralentiza y la aceleración de la velocidad del procesador individual disminuye, la paralelización es la clave para incrementar el rendimiento.La programación de gráficos es un excelente ejemplo: con la informática moderna basada en Shader, píxeles individuales o fragmentos pueden ser renderizados en paralelo. Este es el porqué las tarjetas gráficas modernas en ocasiones disponen de miles de núcleos de procesamiento (GPUs o Unidades de Shader).

Vea también:

- [Ley de Brooks](#ley-de-brooks)
- [Ley de Moore](#ley-de-moore)

### La Teoría de las Ventanas Rotas

[La Teoría de las Ventanas Rotas en Wikipedia](https://es.wikipedia.org/wiki/Teor%C3%ADa_de_las_ventanas_rotas)

La Teoría de las Ventanas Rotas sugiere que las señales visibles de criminalidad (o la falta de cuidado de un entorno) llevan a delitos posteriores y más graves (o a un mayor deterioro del entorno).

Esta teoría se ha aplicado al desarrollo de software, sugiriendo que el código de mala calidad (o la [Deuda Técnica](#por-hacer)) puede llevar a que los esfuerzos por mejorar la calidad se perciban como ignorados o infravalorados, lo que a su vez conduce a más código de mala calidad. Este efecto se propaga en cascada, provocando una gran disminución de la calidad con el tiempo.

Vea también:

- [Deuda Técnica](#por-hacer)
- [The Pragmatic Programming: Software Entropy (en inglés)](https://flylib.com/books/en/1.315.1.15/1/)
- [Coding Horror: The Broken Window Theory (en inglés)](https://blog.codinghorror.com/the-broken-window-theory/)
- [OpenSource: Joy of Programming - The Broken Window Theory (en inglés)](https://opensourceforu.com/2011/05/joy-of-programming-broken-window-theory/)

### Ley de Brooks

[Ley de Brooks en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Brooks)

> Cuando se incorpora una persona en un proyecto, éste se ralentiza en lugar de acelerarse. Brooks también afirmó que "Nueve mujeres no pueden tener un bebé en un mes".

Esta ley sugiere que en muchos casos, intentar acelerar la entrega de un proyecto el cual ya va tarde, agregando más personas, hará que la entrega vaya aún más tarde. Brooks clarifica que esto es una simplificación, sin embargo, el razonamiento general es que el tiempo de aceleración de nuevos recursos y la sobrecarga de comunicación, en el inmediato corto plazo hace que la velocidad caiga. También, muchas tareas pueden no ser divisibles, es decir que pueden no ser fácilmente distribuibles entre más personas, significando que el potencial incremento de velocidad es incluso menor.

La frase común en entregas "Nueve mujeres no pueden tener un bebé en un mes" está relacionada a la Ley de Brooks, en particular, al hecho de que algunos tipos de trabajos no son divisibles ni paralelizables.

Este es el tema central del libro '[El Mítico Hombre Mes](#lista-de-lectura)'.

Vea también:

- [Marcha de la Muerte](#todo)
- [Lista de Lectura: El Mítico Hombre Mes](#reading-list)

### Teorema CAP (Teorema de Brewer)

El Teorema CAP (definido por Eric Brewer) establece que, para un almacén de datos distribuido, solo se pueden garantizar (como mucho) dos de las tres garantías siguientes:

- Consistencia: al leer datos, toda petición recibe los datos _más recientes_ o se devuelve un error
- Disponibilidad: al leer datos, toda petición recibe _una respuesta sin error_, sin la garantía de que sean los datos _más recientes_
- Tolerancia a particiones: cuando falla un número arbitrario de comunicaciones de red entre nodos, el sistema continúa operando como se espera

El núcleo del razonamiento es el siguiente. Es imposible garantizar que no se produzca una partición de red (véanse [Las Falacias de la Computación Distribuida](#las-falacias-de-la-computacion-distribuida)). Por lo tanto, en caso de partición se puede cancelar la operación (aumentando la consistencia y reduciendo la disponibilidad) o continuar (aumentando la disponibilidad pero reduciendo la consistencia).

El nombre proviene de las iniciales de las garantías (Consistencia, Disponibilidad, Tolerancia a particiones, del inglés _Consistency, Availability, Partition Tolerance_). Nótese que es muy importante saber que esto _no_ se relaciona con [_ACID_](#por-hacer), que tiene una definición diferente de consistencia. Más recientemente se ha desarrollado el teorema [PACELC](#por-hacer), que añade restricciones sobre latencia y consistencia cuando la red _no_ está particionada (es decir, cuando el sistema opera con normalidad).

La mayoría de las plataformas modernas de bases de datos reconocen implícitamente este teorema ofreciendo al usuario de la base de datos la opción de elegir entre una operación de alta disponibilidad (que podría incluir una 'lectura sucia') o una operación de alta consistencia (por ejemplo, una 'escritura confirmada por quórum').

Ejemplos del Mundo-Real:

- [Inside Google Cloud Spanner and the CAP Theorem (en inglés)](https://cloud.google.com/blog/products/gcp/inside-cloud-spanner-and-the-cap-theorem) - Entra en detalle en cómo funciona Cloud Spanner, que a primera vista parece una plataforma que ofrece _todas_ las garantías de CAP, pero que bajo el capó es esencialmente un sistema CP.

Vea también:

- [ACID](#por-hacer)
- [Las Falacias de la Computación Distribuida](#las-falacias-de-la-computacion-distribuida)
- [PACELC](#por-hacer)

### Las Tres Leyes de Clarke

[Las Tres Leyes de Clarke en Wikipedia](https://es.wikipedia.org/wiki/Leyes_de_Clarke)

Arthur C. Clarke, escritor británico de ciencia ficción, formuló tres adagios que se conocen como las tres leyes de Clarke. La tercera ley es la más conocida y la más citada.

Estas llamadas leyes son:

- Cuando un científico distinguido pero anciano afirma que algo es posible, casi con seguridad acierta. Cuando afirma que algo es imposible, muy probablemente se equivoca.
- La única forma de descubrir los límites de lo posible es aventurarse un poco más allá de ellos, hacia lo imposible.
- Cualquier tecnología suficientemente avanzada es indistinguible de la magia.

### Ley de Conway

[La Ley de Conway en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Conway)

Esta ley sugiere que los límites técnicos de un sistema reflejan la estructura de la organización. Es comúnmente referido a cuando se observan mejoras de una organización, la Ley de Conway sugiere que si una organización es estructurada en muchas unidades pequeñas y desconectadas, el software que producirá será así. Si una organización es construída más entorno a soluciones 'verticales' las cuales están orientadas alrededor de características o servicios, los sistemas de software también reflejarán esto.

Vea también:

- [El Modelo Spotify](#el-modelo-spotify)

### Ley de Cunningham

[Ley de Cunningham en Wikipedia](https://meta.wikimedia.org/wiki/Cunningham%27s_Law/es)

> La mejor forma de obtener la respuesta correcta en Internet no es hacer una pregunta, es enviar la respuesta errónea.

Acorde a Steven McGeady, Ward Cunningham le aconsejó a principios de los 80: "La mejor forma de obtener la respuesta correcta en Internet no es hacer una pregunta, es enviar una respuesta incorrecta." McGeady lo llamó la Ley de Cunningham, sin embargo Cunningham niega su propiedad diciendo que es una cita errónea. Aunque originalmente se refiere a las interacciones en Usenet, la ley ha sido usada para describir como otras comunidades online funcionan (e.g., Wikipedia, Reddit, Twitter, Facebook).

Vea también:

- [XKCD 386: "Duty Calls" (El Deber Llama)](https://xkcd.com/386/)

### El Número de Dunbar

[El Número de Dunbar en Wikipedia](https://es.wikipedia.org/wiki/N%C3%BAmero_de_Dunbar)

"El número de Dunbar es un límite cognitivo sugerido sobre el número de personas con las que puedes mantener relaciones sociables estables- relaciones en las que un individuo sabe quien es la otra persona and cómo cada persona se relaciona con cada una de las otras personas." Hay algún desacuerdo sobre el número exacto. "... [Dunbar] propuso que los humanos pueden mantener cómodamente solo 150 relaciones estables." El puso el número dentro de un contexto más social, "el número de personas con las que no sentirías vergüenza de invitarlas a tomar una copa
"Dunbar's number is a suggested cognitive limit to the number of people with whom one can maintain stable social relationships— relationships in which an individual knows who each person is and how each person relates to every other person." There is some disagreement to the exact number. "... [Dunbar] proposed that humans can comfortably maintain only 150 stable relationships." He put the number into a more social context, "la cantidad de personas de las que no te sentirías avergonzado por unirte sin invitación a tomar una copa si te topas con ellas en un bar." Estima que el número puede rondar generalmente entre 100 y 250.

Al igual que relaciones estables entre individuos, la relación de un desarrollador con su código base toma esfuerzo mantenerla. Cuando afrontas un gran número de proyectos complicados o creas muchos proyectos, nos apoyamos en convenciones, políticas y modelamos procedimientos para escalar. El número de Dunbar no es solo importante para tener en mente como una oficina crece, también cuando configuramos el alcance de los esfuerzos de un equipo o decidimos cuando debemos invertir en herramientas para asistir en el modelado y automatizar el sobregasto logístico. Poniendo el número en el contexto de ingeniería, es el número de proyectos (o complejidad normalizada de un único proyecto) para los cuales podrías sentirte seguro de unirte para las rondas de soporte telefónico.

Vea también:

- [Ley de Conway](#ley-de-conway)

### El Efecto Dunning-Kruger

[El Efecto Dunning-Kruger en Wikipedia](https://es.wikipedia.org/wiki/Efecto_Dunning-Kruger)

> Si eres incompetente, no puedes saber que eres incompetente... Las habilidades que necesitas para producir una respuesta correcta son exactamente las habilidades que necesitas para reconocer cuál es una respuesta correcta.
>
> ([David Dunning (en inglés)](https://en.wikipedia.org/wiki/David_Dunning))

El efecto Dunning-Kruger es un sesgo cognitivo teórico descrito por David Dunning y Justin Kruger en un estudio y artículo psicológico de 1999. El estudio sugiere que las personas con un nivel bajo de habilidad en una tarea tienden a sobrestimar su capacidad en esa tarea. La razón propuesta para este sesgo es que se requiere una _conciencia_ suficiente de la complejidad de un problema o dominio para que una persona pueda hacerse una opinión informada sobre su capacidad para trabajar en ese dominio.

El efecto Dunning-Kruger se ha usado en ocasiones para describir un efecto relacionado, aunque no necesariamente implícito, que podría describirse como: "cuanto menos entiende una persona un dominio, más probable es que crea que puede resolver con facilidad los problemas de ese dominio, porque es más probable que perciba el dominio como _simple_". Este efecto más general es muy relevante en tecnología: sugeriría que las personas menos familiarizadas con un dominio, como miembros del equipo no técnicos o con menos experiencia, son más propensas a _subestimar_ el esfuerzo necesario para resolver un problema en ese ámbito.

A medida que crece la comprensión y la experiencia de una persona en un dominio, bien puede encontrarse con otro efecto: la tendencia a _sobreestimar_ la capacidad de _otros_ o a _subestimar_ la propia, por haber llegado a ser muy experimentada en el dominio. En todos los casos estos efectos son _sesgos cognitivos_. Como con cualquier sesgo, saber que puede estar presente suele ser suficiente para ayudar a evitar sus problemas — cuando hay conciencia de un sesgo, pueden incluirse más aportaciones y opiniones para intentar eliminarlo. Un sesgo estrechamente relacionado es la [superioridad ilusoria](https://es.wikipedia.org/wiki/Superioridad_ilusoria).

### La Ley de Fitts

[La Ley de Fitts en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Fitts)

La Ley de Fitts predice que el tiempo necesario para desplazarse hasta una zona objetivo es una función de la distancia al objetivo dividida por la anchura del objetivo.

![Diagrama: Ley de Fitts, mostrando la distancia D a un objetivo y la anchura W de ese objetivo](./images/fitts-law.svg)

Las consecuencias de esta ley indican que, al diseñar UX o UI, los elementos interactivos deberían ser tan grandes como sea posible y la distancia entre la zona de atención del usuario y el elemento interactivo tan pequeña como sea posible. Esto tiene consecuencias en el diseño, como agrupar cerca unas de otras las tareas que se usan juntas habitualmente.

También formaliza el concepto de 'esquinas mágicas', las esquinas de la pantalla a las que un usuario puede 'barrer' el ratón para alcanzarlas fácilmente — y donde pueden situarse elementos clave de la interfaz. El botón de inicio de Windows está en una esquina mágica, lo que facilita su selección y, como contraste interesante, el botón de 'cerrar ventana' de macOS _no_ está en una esquina mágica, lo que dificulta pulsarlo por error.

Vea también:

- [The information capacity of the human motor system in controlling the amplitude of movement (en inglés)](https://www.semanticscholar.org/paper/The-information-capacity-of-the-human-motor-system-Fitts/634c9fde5f1c411e4487658ac738dcf18d98ea8d)

### Ley de Gall

[Ley de Gall en Wikipedia (inglés)](https://en.wikipedia.org/wiki/John_Gall_(author)#Gall's_law)

> Un sistema complejo que funciona ha sido evolucionado invariablemente desde un sistema simple que funcionaba. Un sistema complejo diseñado desde cero nunca funcionará y no puede ser arreglado para que funcione. Tienes que comenzar de nuevo con un sistema simple que funcione.
>
> ([John Gall](https://en.wikipedia.org/wiki/John_Gall_(author)))


La Ley de Gall implica que los intentos de _diseñar_ un sistema altamente complejo tenderán siempre a fallar. Sistemas altamente complejos son raramente construidos de una sola vez, estos suelen ser evoluciones de sistemas mucho más simples.

El ejemplo clásico es la World Wide Web (WWW). En su estado actual, es un sistema altamente complejo. Sin embargo, esta fue definida inicialmente como una forma simple de compartir contenido entre instituciones académicas. Esta fue un éxito cumpliendo sus objetivos y evolucionó para llegar a ser más compleja con el tiempo.

Vea también:

- [KISS (Keep It Simple, Stupid)](#el-principio-kiss)

### La Ley de Goodhart

[La Ley de Goodhart en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Goodhart)

> Toda regularidad estadística observada tenderá a colapsar cuando se ejerza presión sobre ella con fines de control.
>
> _Charles Goodhart_

También se cita habitualmente como:

> Cuando una medida se convierte en objetivo, deja de ser una buena medida.
>
> _Marilyn Strathern_

La ley establece que las optimizaciones dirigidas por medidas pueden llevar a la devaluación del propio resultado de la medición. Un conjunto de medidas excesivamente selectivo ([KPIs](https://es.wikipedia.org/wiki/Indicador_clave_de_rendimiento)) aplicado a ciegas a un proceso produce un efecto distorsionado. La gente tiende a optimizar localmente "jugando" con el sistema para satisfacer métricas concretas, en lugar de prestar atención al resultado holístico de sus acciones.

Ejemplos del Mundo-Real:

- Las pruebas sin aserciones satisfacen la expectativa de cobertura de código, a pesar de que la intención de la métrica era crear software bien testeado.
- La puntuación de rendimiento de los desarrolladores medida por el número de líneas enviadas lleva a una base de código injustificadamente hinchada.

Vea también:

- [Goodhart's Law: How Measuring The Wrong Things Drive Immoral Behaviour (en inglés)](https://coffeeandjunk.com/goodharts-campbells-law/)
- [Dilbert sobre el software sin errores (en inglés)](https://web.archive.org/web/20220101185323/https://dilbert.com/strip/1995-11-13)

### La Navaja de Hanlon

[La Navaja de Hanlon en Wikipedia](https://es.wikipedia.org/wiki/Principio_de_Hanlon)

> Nunca atribuyas a la malicia lo que puede ser adecuadamente explicado por la estupidez.
>
> Robert J. Hanlon

Este principio sugiere que las acciones resultantes en un resultado negativo no fueron resultado de una mala intención. En su lugar el resultado negativo es mejor atribuído a que esas acciones y/o el impacto no fueron completamente entendidos.

### La Ley de Hick (Ley de Hick-Hyman)

[La Ley de Hick en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Hick)

> El tiempo de decisión crece logarítmicamente con el número de opciones entre las que se puede elegir.
>
> William Edmund Hick y Ray Hyman

En la ecuación siguiente, `T` es el tiempo para tomar una decisión, `n` es el número de opciones y `b` es una constante que se determina mediante el análisis de los datos.

![Ecuación: T es igual a b multiplicado por el logaritmo en base dos de n más uno](./images/hicks-law.svg)

Esta ley solo se aplica cuando el número de opciones está _ordenado_, por ejemplo, alfabéticamente. Esto está implícito en el logaritmo en base dos — que implica que quien decide realiza en esencia una _búsqueda binaria_. Si las opciones no están bien ordenadas, los experimentos muestran que el tiempo necesario crece de forma lineal.

Esto tiene un impacto significativo en el diseño de interfaces de usuario: garantizar que los usuarios puedan buscar fácilmente entre las opciones conduce a decisiones más rápidas.

También se ha mostrado una correlación en la Ley de Hick entre el CI y el tiempo de reacción, como se recoge en [Speed of Information Processing: Developmental Change and Links to Intelligence (en inglés)](https://www.sciencedirect.com/science/article/pii/S0022440599000369).

Vea también:

- [La Ley de Fitts](#la-ley-de-fitts)

### Ley de Hofstadter

[Ley de Hofstadter en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Hofstadter)

> Siempre lleva más tiempo de lo que esperas, incluso si tienes en cuenta la Ley de Hofstadter.
>
> (Douglas Hofstadter)

Quizás hayas oído esta ley referida a cuando se busca estimar el tiempo que tomará algo. Esto parece una verdad absoluta en el desarrollo de software donde tendemos a no ser muy buenos estimando con precisión cuanto tiempo tomará entregar algo.

Esto proviene del libro '[Gödel, Escher, Bach: An Eternal Golden Braid](#lista-de-lectura)'.

Vea también:

- [Lista de lectura: Gödel, Escher, Bach: An Eternal Golden Braid](#lista-de-lectura)

### Ley de Hutber

[Ley de Hutber en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Hutber%27s_law)

> Mejorar signfica deteriorar.
>
> ([Patrick Hutber (inglés)](https://en.wikipedia.org/wiki/Patrick_Hutber))

Esta ley sugiere que las mejoras realizadas en un sistema llevarán a su deterioro en otras partes, u ocultará otros deterioros, llevando a una degradación total del estado actual del sistema.

Por ejemplo, un decremento en la latencia de respuesta para un end-point particular podría causar problemas de rendimiento y capacidad de procesamiento más adelante en el flujo de peticiones, afectando a un subsistema completamente diferente.

### El Ciclo de Sobreexpectación y La Ley de Amara

[El Ciclo de Sobreexpectación](https://es.wikipedia.org/wiki/Ciclo_de_sobreexpectaci%C3%B3n)

> Tendemos a sobreestimar el efecto de una tecnología a corto plazo y subestimar su efecto a largo plazo.
>
> (Roy Amara)

El Ciclo de Sobreexpectación es una representación visual de la excitación y desarrollo de tecnología a lo largo del tiempo, originalmente producido por Gartner. Se explica mejor de forma visual:

![El Cico de Sobreexpectación](./images/hype-cycle.svg)

*(Referencia de Imagen: Por Jeremykemp en Wikipedia, CC BY-SA 3.0, https://commons.wikimedia.org/w/index.php?curid=10547051)*

En pocas palabras, el ciclo sugiere que hay una típica burbuja de excitación alrededor de cada nueva tecnología y su impacto potencial. Los equipos a veces saltan rápidamente a emplear estas tecnologías y a veces se encuentran a sí mismos decepcionados con los resultados. Esto puede ser porque la tecnología no es aún lo suficientemente madura, o las aplicaciones del mundo real no están completamente desarrolladas. Después de cierto tiempo, las capacidades de la tecnología se incrementan y las oportunidades de ser empleada de forma práctica aumentan permitiendo a los equipos ser finalmente productivos. La frase de Roy Amara resume este hecho de forma breve - "Tendemos a sobreestimar el efecto de una tecnología a corto plazo y subestimarla a largo plazo".

### Ley de Hyrum (La Ley de las Interfaces Implícitas)

[Ley de Hyrum (inglés)](http://www.hyrumslaw.com/)

> Con un número suficiente de usuarios de una API,
> no importa que prometas en el contrato:
> alguien dependerá de todos los comportamientos observables
> de tu sistema.
>
> (Hyrum Wright)

La Ley de Hyrum establece que cuando tienes un _número grande y suficiente de consumidores_ de una API, todos los comportamientos de la API (incluso aquellos no definidos como parte del contrato público) llegarán de forma eventual a ser dependencia de alguien. Un ejemplo trivial pueden ser los elementos no-funcionales como el tiempo de respuesta de una API. Un ejemplo más sutil puede ser qué consumidores están dependiendo en la aplicación de una expresión regular sobre un mensaje de error para determinar el *tipo* de error de una API. Incluso si el contrato público de la API no establece nada acerca del contenido del mensaje de error indicando a los usuarios que deben emplear un código de error, _algunos_ usuarios usarán el mensaje y cambiar el mensaje esencialmente romperá la API para estos usuarios.

Vea también:

- [La Ley de las Abstracciones Permeables](#la-ley-de-las-abstracciones-permeables)
- [XKCD 1172](https://xkcd.com/1172/)


### La Paradoja de Jevons

[La Paradoja de Jevons en Wikipedia](https://es.wikipedia.org/wiki/Paradoja_de_Jevons)

> Es totalmente una confusión de ideas suponer que el uso económico del combustible equivale a un consumo reducido. Muy al contrario es la verdad.
>
> _William Stanley Jevons (1865)_

Llamada así por el economista William Stanley Jevons, quien observó en 1865 que las mejoras en la eficiencia de los motores de carbón llevaron a un consumo de carbón *mayor*, no menor. Los motores más eficientes hicieron que el carbón resultara económicamente atractivo para más aplicaciones, elevando la demanda global.

En software y tecnología:

- Las CPUs más rápidas permiten software más intensivo en recursos
- Los mejores algoritmos de compresión llevan a enviar ficheros más grandes
- Las redes más rápidas dan como resultado páginas web más pesadas

La paradoja sugiere que las ganancias de eficiencia no reducen el uso de recursos, sino que de hecho pueden llevar con el tiempo a un consumo mayor. La [Ley de Wirth](https://es.wikipedia.org/wiki/Ley_de_Wirth) y la [Ley de Andy y Bill (en inglés)](https://en.wikipedia.org/wiki/Andy_and_Bill%27s_law) son también ejemplos de la Paradoja de Jevons aplicada a la computación.

Vea también:

- [Ley de Moore](#ley-de-moore)
- [La Ley de Koomey](#la-ley-de-koomey)

### Entrada-Proceso-Salida (IPO)

[Entrada-Proceso-Salida en Wikipedia (inglés)](https://en.wikipedia.org/wiki/IPO_model)

Los sistemas pueden ser increíblemente complejos, pero normalmente pueden descomponerse en partes más pequeñas que siguen un patrón simple:

1. Se proporciona una entrada
2. Se realiza algún tipo de procesamiento o transformación
3. Se devuelve una salida

Una función de ordenación de un lenguaje o sistema de programación podría ser el ejemplo clásico del patrón IPO, donde una entrada arbitraria se ordena según un predicado y se devuelve. Un servidor web podría modelarse como un sistema IPO, donde las peticiones HTTP se transforman en respuestas HTTP. Un sistema de IA generativa altamente complejo podría modelarse igualmente de esta manera, con la entrada del usuario atravesando un modelo complejo y generándose una respuesta.

El patrón IPO está presente, con distintas formas, en casi todos los dominios tecnológicos: desde los lenguajes de [programación funcional](https://es.wikipedia.org/wiki/Programaci%C3%B3n_funcional), que siguen explícitamente patrones IPO, hasta la [Filosofía Unix](#filosofia-unix), que sugiere que pueden construirse sistemas altamente complejos encadenando muchos programas IPO simples.

Vea también:

- [Filosofía Unix](#filosofia-unix)

### La Ley de Kernighan

> Depurar es dos veces más difícil que escribir el código en primer lugar. Por lo tanto, si se escribe el código con la mayor inteligencia posible, por definición no se es lo suficientemente inteligente para depurarlo.
>
> (Brian Kernighan)

La Ley de Kernighan debe su nombre a [Brian Kernighan](https://es.wikipedia.org/wiki/Brian_Kernighan) y deriva de una cita del libro de Kernighan y Plauger [The Elements of Programming Style (en inglés)](https://en.wikipedia.org/wiki/The_Elements_of_Programming_Style):

> Todo el mundo sabe que depurar es dos veces más difícil que escribir un programa en primer lugar. Así que, si eres tan listo como puedes ser cuando lo escribes, ¿cómo vas a poder depurarlo alguna vez?

Aunque hiperbólica, la Ley de Kernighan argumenta que debe preferirse el código simple al código complejo, porque depurar los problemas que surjan en el código complejo puede ser costoso o incluso inviable.

Vea también:

- [El Principio KISS](#principio-kiss)
- [Filosofía Unix](#filosofia-unix)
- [La Navaja de Occam](#la-navaja-de-occam)

### La Ley de Koomey

[La Ley de Koomey en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Koomey)

> ...con una carga de computación fija, la cantidad de batería necesaria se reducirá a la mitad cada año y medio.
>
> (Jonathan Koomey)

En 2010 el profesor Jonathan Koomey descubrió que la tendencia en el número de computaciones por julio de energía disipada había sido notablemente estable. Esta tendencia se conoció como la Ley de Koomey: la cantidad de batería necesaria para una carga de computación dada se reduciría a la mitad cada 2,5 años.

Koomey realizó un análisis posterior en 2010 y encontró que esta tendencia se había ralentizado, de forma similar a como se había ralentizado la [Ley de Moore](#ley-de-moore). Esto parecía relacionarse con las limitaciones sobre lo pequeños que pueden fabricarse los transistores, así como con el [escalado de Dennard (en inglés)](https://en.wikipedia.org/wiki/Dennard_scaling).

Vea también:

- [Ley de Moore](#ley-de-moore)
- [Escalado de Dennard (en inglés)](https://en.wikipedia.org/wiki/Dennard_scaling)

### La Ley de Linus

[La Ley de Linus en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Linus)

> Con el suficiente número de ojos, todos los errores son triviales.
>
> _Eric S. Raymond_

Esta ley establece simplemente que cuantas más personas pueden ver un problema, mayor es la probabilidad de que alguien ya lo haya visto y resuelto antes, o algo muy similar.

Aunque originalmente se usó para describir el valor de los modelos de código abierto para los proyectos, puede aceptarse para cualquier tipo de proyecto de software. También puede extenderse a los procesos — más revisiones de código, más análisis estático y procesos de prueba multidisciplinares hacen los problemas más visibles y fáciles de identificar.

Una formulación más formal puede ser:

> Dada una base suficientemente grande de beta-testers y co-desarrolladores, casi todo problema se caracterizará rápidamente y podrá ser resuelto por alguien que haya encontrado antes un problema similar.

Esta ley fue nombrada en honor a [Linus Torvalds](https://es.wikipedia.org/wiki/Linus_Torvalds) en el libro de Eric S. Raymond "[La Catedral y el Bazar](https://es.wikipedia.org/wiki/La_catedral_y_el_bazar)".

### Ley de Metcalfe

[Ley de Metcalfe en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Metcalfe's_law)

> En teoría de redes, el número en el que un sistema crece es aproximadamente el cuadrado del número de usuarios de ese sistema.

Esta ley está basada en el número de posibles conexiones por pares dentro de un sistema y está muy relacionado con [La Ley de Reed](#ley-de-reed). Odlyzko y otros han argumentado que ambas leyes (Reed y Metcalfe) exageran el valor de un sistema por no tener en cuenta los límites de la cognición humana en efectos de redes; vea [El Número de Dunbar](#numero-de-dunbar).

Vea también:
- [Ley de Reed](#ley-de-reed)
- [Número de Dunbar](#numero-de-dunbar)

### Ley de Moore

[Ley de Moore en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Moore)

> El número de transistores en un circuito integrado se dobla aproximadamente cada dos años.

A veces empleado para ilustrar la velocidad pura a la que un semiconductor y la tecnología de chips ha mejorado, la predicción de Moore probó ser altamente precisa desde los 70 hasta finales de la primera década de 2000. En los años recientes, la tendencia ha cambiado ligeramente, parcialmente debido a [las limitaciones físicas en el grado en el que los componentes pueden ser miniaturizados (inglés)](https://en.wikipedia.org/wiki/Quantum_tunnelling). Sin embargo, los avances en la paralelización y potencialmente los cambios revolucionarios en la tecnología de semiconductores y computación cuántica puedan significar que la Ley de Moore continúe siendo cierta en las siguientes décadas.

### Ley de Murphy / Ley de Sod

[Ley de Murphy en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Murphy)

> Si algo puede ir mal, irá mal.

Relacionado con [Edward A. Murphy, Jr](https://es.wikipedia.org/wiki/Edward_A._Murphy_Jr.) la _Ley de Murphy_ establece que si algo puede ir mal, irá mal.

Este dicho es muy común entre desarrolladores. A veces algo inesperado sucede cuando se desarrolla, se hacen pruebas o incluso en producción. Esto puede relacionarse también a la (más común en inglés británico) _Ley de Sod_:

> Si algo puede ir mal, irá mal, en el peor momento posible.

Estas leyes son generalmente empleadas en sentido cómico. Sin embargo, tales fenómenos como la [_Sesgo de Confirmación_](#por-hacer) y [_Sesgo de Selección_](#por-hacer) pueden llevar a la gente a sobre-enfatizar estas leyes (la mayoría de las veces cuando las cosas funcionan, estas pasan sin tenerse en cuenta, mientras que los fallos son muy notalbes y entran más en las conversaciones).

Vea también:

- [Sesgo de Confirmación](#por-hacer)
- [Sesgo de Selección](#por-hacer)

### La Navaja de Occam

[La Navaja de Occam en Wikipedia](https://es.wikipedia.org/wiki/Navaja_de_Ockham)

> Las entidades no deben multiplicarse sin necesidad.
>
> Guillermo de Ockham

La navaja de Occam dice que, entre varias soluciones posibles, la más probable es la que tiene el menor número de conceptos y suposiciones. Esta solución es la más simple y resuelve únicamente el problema dado, sin introducir complejidad accidental ni posibles consecuencias negativas.

Vea también:

- [YAGNI](#yagni)
- [No Silver Bullet: complejidad accidental y esencial (en inglés)](https://en.wikipedia.org/wiki/No_Silver_Bullet)
- [Lean Software Development: Eliminate Waste (en inglés)](https://en.wikipedia.org/wiki/Lean_software_development#Eliminate_waste)

### Ley de Parkinson

[Ley de Parkinson en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Parkinson)

> El trabajo se expande hasta llenar el tiempo disponible para que se termine.

En su contexto original, esta Ley se basó en estudios de burocracias. Esta podía ser aplicada de forma pesimista a las iniciativas de desarrollo de software, la teoría sería que los equipos serán ineficientes hasta que la fecha de entrega esté cerca, entonces se apresurarán a completar el trabajo para la entrega, haciendo la fecha de entrega real de algún modo arbitraria.

Si esta ley se combina con la [Ley de Hofstadter](#ley-de-hofstadter), un punto de vista incluso más pesimista es alcanzado - el trabajo se expandirá hasta rellenar el tiempo disponible para su compleción y *aún tomará más tiempo del esperado*.

Vea también:

- [Ley de Hofstadter](#ley-de-hofstadter)

### Efecto de Optimización Prematura

[Optimización Prematura en Wikipedia](https://es.wikipedia.org/wiki/Optimizaci%C3%B3n_de_software#Cu%C3%A1ndo_optimizar)

> Debemos olvidar las pequeñas eficiencias, por ejemplo, el 97% del tiempo: la optimización prematura es la raíz de todos los males.
>
> [(Donald Knuth, diciembre de 1974)](https://twitter.com/realdonaldknuth)

En el documento de Donald Knuth titulado [Programación Estructurada con Mandatos Go To (inglés)](http://wiki.c2.com/?StructuredProgrammingWithGoToStatements), escribió: "Los programadores desperdician enormes cantidades de tiempo pensando o preocupándose acerca de la velocidad de partes no-críticas de sus programas, y esos intentos de eficiencia en realidad tienen un impacto negativo cuando consideramos la depuración o el mantenimiento. Debemos olvidar las pequeñas eficiencias, por ejemplo, el 97% del tiempo: **la optimización prematura es la raíz de todos los males**. Aunque no debemos dejar pasar nuestras oportunidades en ese crítico 3%."

Sin embargo, _Premature Optimization_ puede ser definido (en términos menos cargados) como nosotros sabemos lo que tenemos que hacer.

### Ley de Putt

[Ley de Putt (inglés)](https://en.wikipedia.org/wiki/Putt%27s_Law_and_the_Successful_Technocrat)

> La Tecnología es dominada por dos tipos de personas, aquellos quienes comprenden lo que no controlan y aquellos quienes controllan lo que no entienden.

La Ley de Putt a veces es seguida por el Corolario de Putt:

> Cada jerarquía técnica, con el tiempo, desarrolla una inversión de competencia.

Estos mandatos sugieren que debido a varios criterios de selección y tendencias en cómo los grupos se organizan, habrá un número de personas cualificadas en los niveles de trabajo de una organización técnica y una cantidad de personas en roles directivos que no son conscientes de las complejidades y desafíos del trabajo que están manejando. Esto puede ser debido al fenómenos tales como [El Principio de Peter](#el-principio-de-peter) o [El Principio de Dilbert](#el-principio-de-dilbert).

Sin embargo, debe enfatizarse que leyes como esta son generalizaciones amplias y pueden aplicarse a _algunos_ tipos de organizaciones y no a otras.

Vea también:

- [El Principio de Peter](#el-principio-de-peter)
- [El Principio de Dilbert](#el-principio-de-dilbert)

### La Ley de Reed

[La Ley de Reed en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Reed's_law)

> La utilidad de redes grandes, particularmente redes sociales, escala exponencialmente con el tamaño de la red.

Esta ley está basada en la teoría de grafos, donde la utilidad escala como el número de posibles sub-grupos, el cuál es más rápido que el número de participantes o el número de posibles conexiones p
Esta ley se basa en la teoría de grafos, donde la utilidad se escala como el número de subgrupos posibles, que es más rápido que el número de participantes o el número de posibles conexiones por pares. Odlyzko y otros han argumentado que la Ley de Reed exagera la utilidad del sistema al no tener en cuenta los límites de la cognición humana sobre los efectos de la red; ver [El Número de Dunbar](#numero-de-dunbar).

See also:
- [La Ley de Metcalfe's Law](#metcalfes-law)
- [Número de Dunbar](#numero-de-dunbar)

### La Amarga Lección (The Bitter Lesson)

[La Amarga Lección, de Richard S. Sutton (en inglés)](http://www.incompleteideas.net/IncIdeas/BitterLesson.html)

> La mayor lección que puede extraerse de 70 años de investigación en IA es que los métodos generales que aprovechan la computación son en última instancia los más efectivos, y por un gran margen.
>
> Richard S. Sutton (2019)

La "Amarga Lección", enunciada por [Richard S. Sutton](https://es.wikipedia.org/wiki/Richard_S._Sutton), dice que la escala (tanto en datos como en capacidad de computación) ha impulsado los avances más significativos de la investigación en IA, más que las sutilezas de los propios métodos de investigación.

A continuación sugiere que esto indica que debería dejarse de intentar construir modelos simplificados (o incluso complejos) de la mente, ya que la historia ha mostrado que, a largo plazo, estos siempre han acabado en fracaso comparados con (por ejemplo) escalar la capacidad de las redes neuronales y aplicar métodos existentes como la convolución.

### El Efecto Ringelmann

[El Efecto Ringelmann en Wikipedia](https://es.wikipedia.org/wiki/Efecto_Ringelmann)

El Efecto Ringelmann es la tendencia de un individuo a volverse cada vez más ineficiente a medida que más personas participan en una tarea. En otras palabras, cuantos más individuos se añaden a un equipo, más disminuye el rendimiento individual medio. Se cree que hay múltiples causas en juego, incluida la pérdida de motivación (la "[pereza social](https://es.wikipedia.org/wiki/Pereza_social)", en inglés _social loafing_) y los desafíos relacionados con la coordinación.

Vea también:

- [Ley de Brooks](#ley-de-brooks)

### Ley de Conservación de Complejidad (Ley de Tesler)

[La Ley de Conservación de Complejidad en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Law_of_conservation_of_complexity)

Esta ley establece que hay una cierta cantidad de complejidad en un sistema la cuál no puede ser reducida.

Cierta complejidad en un sistema puede ser 'involuntaria'. Es consecuencia de una estructura deficiente, errores o tan solo un mal modelo de un problema a resolver. La complejidad involuntaria puede ser reducida (o eliminada). Sin embargo, cierta complejidad es 'intrínseca' como consecuencia de la complejidad inherente de un problema que se está resolviendo. Esta complejidad puede ser desplazada, pero no eliminada.

Un elemento interesate de esta ley es la sugerencia de que incluso simplificando el sistema entero, la complejidad intrínseca no se reduce, esta se _desplaza hacia el usuario_, el cuál debe comportarse de una forma compleja.

### La Ley de Deméter

[La Ley de Deméter en Wikipedia](https://es.wikipedia.org/wiki/Ley_de_Demeter)

> No hables con extraños.

La Ley de Deméter, también conocida como "El Principio de Mínimo Conocimiento", es un principio de diseño de software, especialmente relevante en lenguajes orientados a objetos.

Establece que una unidad de software solo debería comunicarse con sus colaboradores inmediatos. Un objeto `A` con una referencia al objeto `B` puede llamar a sus métodos, pero si `B` tiene una referencia al objeto `C`, `A` no debería llamar a los métodos de `C`. Así, si `C` tiene un método `doThing()`, `A` no debería invocarlo directamente; `B.getC().doThis()`.

Seguir este principio limita el alcance de los cambios, haciéndolos más fáciles y seguros en el futuro.

### Ley de las Abstracciones Permeables

[La Ley de las Abstracciones Permeables en Joel on Software (inglés)](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/)

> Toda abstracción no trivial, en algún grado, es permeable.
>
> ([Joel Spolsky](https://twitter.com/spolsky))

Esta ley establece que las abstracciones, las cuales son generalmente usadas en computación para simplificar el trabajo con sistemas complicados, en ciertas situaciones 'filtrarán' sus elementos a un sistema subyacente, haciendo que la abstracción se comporte de una forma inesperada.

Un ejemplo puede ser la carga de un fichero y lectura de sus contenidos. Las APIs del sistema de ficheros son una _abstracción_ del bajo nivel de los sistemas del kernel, los cuales son en sí mismos abstracciones de los procesos físicos relacionados con el cambio de información en un disco magnético (o memoria flash para un SSD). En la mayoría de los casos, funcionará la abstracción de tratar al fichero como un flujo de datos binarios. Sin embargo, para un disco magnético, leer datos secuenciales puede ser *significativamente* más rápido que los accesos aleatorios (debido al aumento de la sobrecarga de fallas), pero no para un disco SSD donde este aumento no estará presente. Los detalles subyacentes necesitarán ser entendidos para tratar cada caso (por ejemplo, índices de base de datos son estructurados para reducir la sobrecarga del acceso aleatorio), la abstracción 'filtra' detalles de la implementación al desarrollador que pueda necesitar tener en cuenta.

El ejemplo anterior puede llegar a ser aún más complejo cuando _más_ abstracciones sean introducidas. El sistema operativo Linux permite acceder a ficheros en red pero representados de forma local como ficheros 'normales'. Esta abstracción 'filtrará' si hay errores de red. Si un desarrollador trata estos ficheros como 'normales', sin considerar el hecho de que puedan estar sujetos a latencia de red y fallos, las soluciones serán defectuosas.

El artículo que describe esta ley sugiere que una dependenica excesiva de abstracciones, combinada con un entendimiento deficiente del proceso subyacente, en realidad hace que tratar con el problema sea _más_ complejo en algunos casos.

Vea también:

- [Ley de Hyrum](#ley-de-hyrum-la-ley-de-las-interfaces-implicitas)

Ejemplos del Mundo-Real:

- [Inicio lento en Photoshop (inglés)](https://forums.adobe.com/thread/376152) - un problema que encontré en el pasado. Photoshop podría tener un inicio lento, algunas veces tomando incluso minutos. Parece que el problema fue debido a que al inicio lee cierta información sobre la impresora por defecto. Sin embargo, si la impresora está en red, esto puede tomar mucho tiempo. La _abstracción_ de una impresora en red siendo presentada al sistema de forma similar a una impresora local causó un problema para usuarios en situaciones de conectividad de red deficiente.

### La Ley del Instrumento

[La Ley del Instrumento en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Law_of_the_instrument)

> Yo lo llamo la ley del instrumento, y puede formularse como sigue: dale un martillo a un niño pequeño y descubrirá que todo lo que encuentra necesita ser golpeado.
>
> _Abraham Kaplan_

> Si lo único que tienes es un martillo, todo parece un clavo.
>
> _Abraham Maslow_

En el contexto de la programación, esta ley sugiere que la gente tiende a usar las herramientas con las que está familiarizada, en lugar de la mejor herramienta posible. Esta dependencia excesiva de una herramienta familiar es un antipatrón denominado 'el martillo dorado'.

Vea también:

- [Avoiding the law of the instrument (en inglés)](https://web.archive.org/web/20210224172007/https://josemdev.com/avoiding-the-law-of-the-instrument/)
- [Anti-Pattern - The Golden Hammer (en inglés)](https://archive.org/details/antipatternsrefa0000unse/page/111/mode/2up)

### Ley de la Trivialidad

[Ley de la Trivialidad en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Law_of_triviality)

Esta ley sugiere que los grupos invertirán mucho más tiempo y atención a problemas triviales y cosméticos que a problemas serios y sustanciales.

El ejemplo común y ficticio usado para ilustrarlo es que un comité aprobando planes para una planta nuclear invertirá la mayor parte del tiempo discutiendo la estructura del aparcamiento de bicicletas que diseños mucho más importantes para la planta nuclear en sí misma. Puede ser difícil hacer aportes valiosos en las discusiones sobre temas muy grandes y complejos sin un alto grado de experiencia y preparación en el tema. Sin embargo, la gente quiere ser vista contribuyendo de forma valiosa. De ahí la tendencia a enfocarse demasiado en detalles pequeños, los cuales pueden ser razonados fácilmente, pero no necesariamente de particular importancia.

El ejemplo ficticio de arriba nos lleva al uso del término 'Aparcamiento de Bicicletas' (Bike Shedding) como una expresión para el desperdicio del tiempo en detalles triviales.

### Filosofía Unix

[La Filosofía Unix en Altenwald](https://altenwald.org/2008/09/22/filosofia-unix/)

La Filosofía Unix es que los componentes de software debe ser pequeños y enfocados en hacer tan solo una cosa bien. Esto puede hacer más fácil construir sistemas a través de la composición conjunta de pequeñas, simples y bien definidas unidades mejor que usar programas grandes, complejos y multi-propósito.

Prácticas modernas como 'Arquitectura de Microservicios' pueden ser pensadas como una aplicación de esta ley, donde los servicios son pequeños, enfocados y hacen una cosa específica, permitiendo componer comportamientos más complejos compuestos de bloques de construcción simples.

### La Regla del Scout

[La Regla del Scout en O'Reilly (en inglés)](https://www.oreilly.com/library/view/97-things-every/9780596809515/ch08.html)

> Deja siempre el código mejor de como lo encontraste.
>
> (Robert C. Martin (Uncle Bob))

Basada en la "Regla del Scout", que es "deja siempre el campamento más limpio de como lo encontraste", la Regla del Scout en programación es simplemente "deja siempre el código más limpio de como lo encontraste".

Esta regla se introdujo en el primer capítulo del libro [Clean Code](https://www.goodreads.com/book/show/3735293-clean-code) de Bob Martin. La regla sugiere que los desarrolladores deberían realizar 'refactorización optimista', es decir, esforzarse en mejorar la calidad global del código en el que se trabaja. Si se ve un fallo, intentar corregirlo o limpiarlo. Sin embargo, al hacer cambios en código que parece incorrecto, puede valer la pena recordar ¡[La Valla de Chesterton (Chesterton's Fence)](#la-valla-de-chesterton-chestertons-fence)!

Vea también:

- [Lista de Lectura: Clean Code](#lista-de-lectura)
- [La Valla de Chesterton (Chesterton's Fence)](#la-valla-de-chesterton-chestertons-fence)
- [La Teoría de las Ventanas Rotas](#la-teoria-de-las-ventanas-rotas)

### El Efecto del Segundo Sistema

[El Efecto del Segundo Sistema en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Second-system_effect)

[El Efecto del Segundo Sistema en _El Mítico Hombre-Mes_ (en inglés)](https://pages.cs.wisc.edu/~param/quotes/man-month.html)

> El segundo sistema es el más peligroso que una persona diseña jamás.
>
> (Frederick P. Brooks Jr.)

El Efecto del Segundo Sistema describe la tendencia a que a un primer sistema exitoso le siga un segundo sistema sobreingenierizado o hinchado. Frederick P. Brooks Jr. introdujo la expresión en _El Mítico Hombre-Mes_, donde argumentaba que un primer sistema suele construirse de forma conservadora porque sus diseñadores aún están aprendiendo y proceden con cautela.

Tras ese éxito inicial, las ideas aplazadas y la confianza crecida pueden hacer el segundo sistema más ambicioso. Esto es relevante para las reescrituras, los grandes proyectos de "versión 2" y las reconstrucciones de plataformas: un sistema de reemplazo puede ser útil cuando la primera versión ya ha enseñado al equipo cuál es el problema real, pero también puede volverse más difícil de construir, entender y mantener si intenta resolver de golpe demasiadas necesidades futuras especulativas.

Vea también:

- [Ley de Brooks](#ley-de-brooks)
- [Ley de Gall](#ley-de-gall)
- [El Principio KISS](#principio-kiss)
- [YAGNI](#yagni)

Ejemplos del Mundo-Real:

- [OS/360](https://es.wikipedia.org/wiki/OS/360) - Brooks usó el OS/360 de IBM como ejemplo clave del Efecto del Segundo Sistema en _El Mítico Hombre-Mes_, contrastando su ambicioso alcance con los sistemas operativos anteriores y más simples de IBM.

### El Modelo Spotify

[El Modelo Spotify en Spotify Labs (inglés)](https://labs.spotify.com/2014/03/27/spotify-engineering-culture-part-1/)

El Modelo Spotify es un enfoque a una estructura de organización la cual ha sido popularizada por 'Spotify'. En este modelo, los equipos son organizados alrededor de características en lugar de tecnologías.

El Modelo Spotify también popularizó los conceptos de Tribus, Gremios y Capítulos, los cuales son otros componentes de su estructura de organización.

### La Regla de las Dos Pizzas

> Si un equipo no puede alimentarse con dos pizzas, es demasiado grande.
>
> (Jeff Bezos)

Esta regla sugiere que, independientemente del tamaño de la empresa, los equipos deberían ser lo suficientemente pequeños como para poder alimentarse con dos pizzas. Atribuida a Jeff Bezos y a Amazon, esta creencia sugiere que los equipos grandes son inherentemente ineficientes. Lo apoya el hecho de que, a medida que el tamaño del equipo crece linealmente, los enlaces entre personas crecen cuadráticamente; por tanto, el coste de coordinarse y comunicarse también crece cuadráticamente. Si ese coste de coordinación es esencialmente sobrecarga, entonces deberían preferirse los equipos pequeños.

El número de enlaces entre personas puede expresarse como `n(n-1)/2`, donde n = número de personas.

![Diagrama: un grafo completo de siete nodos, mostrando un enlace entre cada par de personas](./images/complete-graph.svg)

### La Ley de Twyman

[La Ley de Twyman en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Twyman%27s_law)

> Cuanto más inusuales o interesantes son los datos, más probable es que sean el resultado de un error de un tipo u otro.

Esta ley sugiere que, cuando hay puntos de datos particularmente inusuales, es más probable que sean el resultado de errores o de manipulación. Por ejemplo, si un conjunto de datos con resultados de salto de longitud de un evento deportivo mostrara un valor máximo de 20 metros (más del doble del récord mundial), es más probable que se deba a un error (como registrar el valor en pies en lugar de en metros) que a un salto inusualmente largo. En este caso también es más probable que los resultados hayan sido manipulados.

Vea también:

- [Estándar de Sagan](#por-hacer)

### Ley de Wadler

[Ley de Wadler en wiki.haskell.org (inglés)](https://wiki.haskell.org/Wadler's_Law)

> En cualquier diseño de lenguaje, el total de tiempo invertido en discutir una característica en su lista es proporcional a dos elevado a la potencia de su posición:
>
> 0. Semántica
> 1. Sintaxis
> 2. Sintaxis Léxica
> 3. Sintaxis Léxica de Comentarios
>
> (En pocas palabras, por cada hora invertida en semántica, 8 horas serán invertidas en la sintaxis de los comentarios).

Similar a [La Ley de la Trivialidad](#ley-de-la-trivialidad), la Ley de Walder establece que cuando un se diseña un lenguaje, la cantidad de horas invertida en las estructuras del lenguaje es desproporcionadamente alta en comparación a la importancia de estas características.

Vea también:

- [La Ley de la Trivialidad](#ley-de-la-trivialidad)

### La Ley de Wheaton

[El Enlace (en inglés)](http://www.wheatonslaw.com/)

[El Día Oficial (en inglés)](https://dontbeadickday.com/)

> No seas un gilipollas.
>
> _Wil Wheaton_

Acuñada por Wil Wheaton (Star Trek: La Nueva Generación, The Big Bang Theory), esta ley simple, concisa y poderosa persigue un aumento de la armonía y del respeto dentro de una organización profesional. Puede aplicarse al hablar con compañeros de trabajo, al realizar revisiones de código, al rebatir otros puntos de vista, al hacer crítica y, en general, en la mayoría de las interacciones profesionales que las personas tienen entre sí.

## Principios

Los Principios son generalmente más propensos a ser pautas relacionadas al diseño.

### Todos los Modelos Están Equivocados (Ley de George Box)

[Todos los Modelos Están Equivocados en Wikipedia (inglés)](https://en.wikipedia.org/wiki/All_models_are_wrong)

> Todos los modelos están equivocados, pero algunos son útiles.
>
> _George Box_

Este principio sugiere que todos los modelos de sistemas son defectuosos, pero que, mientras no sean _demasiado_ defectuosos, pueden ser útiles. El principio tiene sus raíces en la estadística, pero se aplica igualmente a los modelos científicos y computacionales.

Un requisito fundamental de la mayoría del software es modelar un sistema de algún tipo. Independientemente de que el sistema modelado sea una red de computadoras, una biblioteca, un grafo de conexiones sociales o cualquier otro tipo de sistema, el diseñador tendrá que decidir el nivel de detalle apropiado del modelo. Un detalle excesivo puede llevar a demasiada complejidad; un detalle insuficiente puede impedir que el modelo sea funcional.

Vea también:

- [Ley de las Abstracciones Permeables](#ley-de-las-abstracciones-permeables)

### La Valla de Chesterton (Chesterton's Fence)

[La Valla de Chesterton en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Wikipedia:Chesterton%27s_fence)

> No deberían hacerse reformas hasta que se entienda el razonamiento detrás del estado actual de las cosas.

Este principio es relevante en la ingeniería de software al eliminar deuda técnica. Cada línea de un programa fue escrita originalmente por alguien por alguna razón. La Valla de Chesterton sugiere que debería intentarse comprender por completo el contexto y el significado del código antes de cambiarlo o eliminarlo, incluso si a primera vista parece redundante o incorrecto.

El nombre de este principio proviene de un relato de [G.K. Chesterton](https://es.wikipedia.org/wiki/G._K._Chesterton). Un hombre se encuentra una valla que cruza la carretera por en medio. Se queja al alcalde de que esa valla inútil estorba y pide retirarla. El alcalde pregunta por qué está ahí la valla en primer lugar. Cuando el hombre responde que no lo sabe, el alcalde dice: "Si no conoces su propósito, desde luego no voy a permitir que la retires. Ve a averiguar para qué sirve, y entonces quizá te deje destruirla."

### El Principio de Kerckhoffs

[El Principio de Kerckhoffs en Wikipedia](https://es.wikipedia.org/wiki/Principios_de_Kerckhoffs)

> "...diseña tu sistema asumiendo que tus adversarios lo conocen en detalle."
>
> _Formulación del Principio de Kerckhoffs por Steven M. Bellovin_

Este principio de la criptografía fue un axioma creado por el criptógrafo Auguste Kerckhoffs. Estableció que un criptosistema debería ser seguro incluso si todo lo relativo al sistema, salvo la clave, es de conocimiento público. No debe confundirse con la _"seguridad por oscuridad"_.

El estándar de oro para cualquier sistema de custodia de secretos es que los detalles de la implementación deberían distribuirse públicamente, sin sacrificar ni comprometer la seguridad de dicho sistema.

La historia de la criptografía ha mostrado que la discusión y el análisis abiertos de los sistemas criptográficos llevan a sistemas mejores y más seguros — ya que los investigadores pueden poner a prueba y exponer vulnerabilidades potenciales.

- [Máxima de Shannon](#por-hacer)

### El Efecto del Mar Muerto

[El Efecto del Mar Muerto en Bruce F. Webster (en inglés)](http://brucefwebster.com/2008/04/11/the-wetware-crisis-the-dead-sea-effect/)

> "...[L]os ingenieros de TI más talentosos y eficaces son los más propensos a marcharse — a evaporarse... [quienes tienden a] permanecer [son] el 'residuo': los ingenieros de TI menos talentosos y eficaces."
>
> _Bruce F. Webster_

El "Efecto del Mar Muerto" sugiere que, en cualquier organización, las habilidades/talento/eficacia de los ingenieros es a menudo inversamente proporcional a su tiempo en la empresa.

Normalmente, a los ingenieros altamente cualificados les resulta fácil encontrar empleo en otros lugares y son los primeros en hacerlo. Los ingenieros con habilidades obsoletas o débiles tenderán a permanecer en la empresa, ya que encontrar empleo en otro lugar resulta difícil. Esto es especialmente pronunciado si han ido ganando subidas salariales durante su tiempo en la empresa, ya que puede ser complicado obtener una remuneración equivalente en otro sitio.

### El Principio de Dilbert

[El Principio de Dilbert en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Dilbert_principle)

> Las compañías tienden sistémicamente a promocionar empleados incompetentes a dirección para eliminarlos del flujo de trabajo.
>
> _Scott Adams_

Un concepto de administración desarrollado por Scott Adams (creador de la tira cómica de Dilbert), el Principio de Dilbert está inspirado por [El Principio de Peter](#el-principio-de-peter). Bajo el Principio de Dilbert, los empleados que nunca fueron competentes son promocionados a cargos directivos para limitar el daño que pueden hacer. Adams primero explicó el principio en 1995 en un artículo del Wall Street Journal y lo expandió en su libro de negocios publicado en 1996, [The Dilbert Principle (inglés)](#lista-de-lectura).

Vea también:

- [El Principio de Peter](#el-principio-de-peter)
- [Ley de Putt](#ley-de-putt)

### El Principio de Pareto (La Regla 80/20)

[El Principio de Pareto en Wikipedia](https://es.wikipedia.org/wiki/Principio_de_Pareto)

> La mayoría de cosas en la vida no se distribuyen de forma uniforme.

El Principio de Pareto sugiere que en algunos casos, la mayoría de los resultados vienen de la minoría de entradas:

- El 80% de un cierto trozo de software puede ser escrito con el 20% del total de tiempo asignado (a la inversa, el 20% del código más difícil toma el 80% del tiempo).
- El 20% del esfuerzo produce el 80% del resultado
- El 20% del trabajo crea el 80% de los ingresos
- El 20% de los fallos causa el 80% de los problemas
- El 20% de las características se emplean 80% más que el resto

En los años 1940s el ingeniero americano-romaní Dr. Joseph Juran, quien es ampliamente reconocido por atribuírsele ser el padre del control de calidad, [comenzó a aplicar el principio de Pareto a problemas de calidad](https://es.wikipedia.org/wiki/Joseph_Juran).

Este principio es también conocido como: La Regla 80/20, La Ley de los Pocos Vitales y el Principio del Factor de Escasez.

Ejemplos del Mundo-Real:

- En 2002 Microsoft reportó que arreglando el 20% de los errores más reportados, 80% de los errores relacionados y los crashes en Windows y Office habían sido eliminados ([Referencia (en inglés)](https://www.crn.com/news/security/18821726/microsofts-ceo-80-20-rule-applies-to-bugs-not-just-features.htm)).

### El Principio de Shirky

[El Principio de Shirky explicado (en inglés)](https://kk.org/thetechnium/the-shirky-prin/)

> Las instituciones tratarán de preservar el problema del que son la solución.
>
> _Clay Shirky_

El Principio de Shirky sugiere que las soluciones complejas — una empresa, una industria o una tecnología — pueden llegar a estar tan centradas en el problema que resuelven que, sin querer, pueden perpetuar el propio problema. Esto puede ser deliberado (una empresa empeñada en encontrar nuevos matices de un problema que justifiquen el desarrollo continuo de una solución) o inadvertido (la incapacidad o falta de voluntad de aceptar o construir una solución que resuelva el problema por completo o que lo haga innecesario).

Relacionado con

- La famosa frase de Upton Sinclair, _"Es difícil lograr que un hombre entienda algo cuando su salario depende de que no lo entienda"_
- _El Dilema del Innovador_ de Clay Christensen

Vea también:

- [El Principio de Pareto (La Regla 80/20)](#el-principio-de-pareto-la-regla-8020)

### El Loro Estocástico (The Stochastic Parrot)

[Sobre los peligros de los loros estocásticos - Bender, Gebru, et al. (2021) (en inglés)](https://dl.acm.org/doi/10.1145/3442188.3445922)

> Al contrario de lo que puede parecer cuando observamos su salida, un LM es un sistema que une al azar secuencias de formas lingüísticas que ha observado en su inmenso conjunto de datos de entrenamiento, según información probabilística sobre cómo se combinan, pero sin referencia alguna al significado: un loro estocástico.
>
> _Emily M. Bender, Timnit Gebru, et al. (2021)_

El término sostiene que los Grandes Modelos de Lenguaje (LLMs) producen secuencias de texto estadísticamente probables a partir de los datos de entrenamiento, sin comprensión genuina. En esencia: una salida que suena segura de sí misma no es evidencia de corrección ni de comprensión.

Los modelos pueden (y de hecho lo hacen) "alucinar" — produciendo salidas que suenan plausibles o afirmando con seguridad cosas demostrablemente erróneas. Esto no devalúa estos modelos, pero sí destaca características importantes que deben tenerse en cuenta al usarlos.

Vea también:

- [La Amarga Lección (The Bitter Lesson)](#la-amarga-leccion-the-bitter-lesson)
- [Todos los Modelos Están Equivocados (Ley de George Box)](#todos-los-modelos-estan-equivocados-ley-de-george-box)

### El Principio de Peter

[El Principio de Peter en Wikipedia](https://es.wikipedia.org/wiki/Principio_de_Peter)

> La gente en una jerarquía tiende a ascender hasta su "nivel de incompetencia".
>
> _Laurence J. Peter_

Un concepto de administración de Laurence J. Peter, el Principio de Peter observa que la gente que es buena en sus trabajos es promocionada hasta llegar a un nivel donde ya no son tan exitosos (su "nivel de incompetencia"). En este punto, como ellos son más _senior_, son menos propensos a ser eliminados de la organización (a menos que su rendimiento sea espectacularmente malo) y continuarán en un rol en el que tienen pocas habilidades intrínsecas. Las habilidades que les hicieron exitosos no son necesariamente las habilidades requeridas para sus nuevos puestos.

Este es de particular interés para los ingenieros - quienes inicialmente comienzan en roles profundamente técnicos, pero a veces tienen una carrera la cual les guía a _administrar_ a otros ingenieros - los cuales requieren un conjunto fundamentalmente diferente de habilidades.

Vea también:

- [El Principio de Dilbert](#el-principio-de-dilbert)
- [La Ley de Putt](#ley-de-putt)

### El Principio de Robustez (Ley de Postel)

[El Principio de Robustez en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Robustness_principle)

> Sé conservador en lo que haces y liberal con lo que recibes de otros.

A veces aplicado en desarrollo de aplicaciones de servidor, este principio establece que lo que tú envias a otros debe ser tan mínimo y consensuado como sea posible, pero lo que deberías tener como objetivo es permitir la entrada no consensuada si es que puede ser procesada.

El objetivo de este principio es construir sistemas los cuales sean robustos, tanto que puedan manejar entradas algo deficientes si aún pueden ser entendidas. Sin embargo, hay potenciales implicaciones de seguridad acerca de aceptar entradas mal formadas, particularmente si el procesamiento de tales entradas no ha sido bien testeado.

### SOLID

Este es un acrónimo el cual se refiere a:

* S: [El Principio de Responsabilidad Única](#principio-de-responsabilidad-unica) (S por _Single Responsability_ del inglés)
* O: [El Principio Abierto/Cerrado](#principio-abierto-cerrado) (O por _Open/Close_)
* L: [El Principio de Sustitución de Liskov](#principio-de-sustitucion-de-liskov) (L por _Liskov_)
* I: [El Principio de Segregación de Interfaces](#principio-de-segregacion-de-interfaces) (I por _Interfaces Segregation_)
* D: [El Principio de Inversión de Dependencia](#principio-de-inversion-de-dependencia)

Estos son los principios clave en la [Programación Orientada a Objetos](#por-hacer). Los principios de diseño tales como estos deben servir de ayuda a desarrolladores para construir sistemas más mantenibles.

### Principio de Responsabilidad Única

[El Principio de Responsabilidad Única en Wikipedia](https://es.wikipedia.org/wiki/Principio_de_responsabilidad_%C3%BAnica)

> Cada módulo o clase debe tener una tan solo una única responsabilidad.

El primero de los principios '[SOLID](#solid)'. Este principio sugiere que los módulos o clases deben hacer una única cosa y solo una. En términos más prácticos, esto quire decir que una único, pequeño cambio a una característica de un programa debe requerir un cambio en un solo componente. Por ejemplo, cambiar como una contraseña es validada por complejidad debe requerir un cambio en solo una parte del programa.

Teóricamente, esto debe hacer el código más robusto (sólido) y fácil de cambiar. Sabiendo que un componente el cual está siendo modificado tiene una única responsabilidad sólo significa que _comprobar_ ese cambio dede ser más fácil. Usando el ejemplo anterior, cambiar el componente de complejidad de la contraseña debe solo afectar a las características relacionadas con la complejidad de la contraseña. Puede ser mucho más difícil tener en cuenta el impacto de un cambio en un componente el cual tiene muchas responsabilidades.

Vea también:

- [Programación Orientada a Objetos](#por-hacer)
- [SOLID](#solid)

### Principio de Abierto/Cerrado

[Principio de Abierto/Cerrado](https://es.wikipedia.org/wiki/Principio_de_abierto/cerrado)

> Las entidades deben estar abiertas para ser extendidas y cerradas para ser modificadas.

El segundo de los principios '[SOLID](#solid). Este principio establece que las entidades (las cuales pueden ser clases, módulos, funciones u otras similares) deben tener la capacidad para ser _extendidas_ (ampliadas), pero de la misma forma debe _existir_ en su comportamiento la capacidad de no ser modificadas.

Como un ejemplo hipotético, imagina un módulo el cual es capaz de convertir un documento Markdown en uno HTML. Si el módulo puede ser ampliado para manejar nuevas características de Markdown, sin modificar el funcionamiento interno del módulo, entonces podemos decir que está abierto para ser ampliado para su extensión. Si el módulo _no_ pudiera ser modificado por un consumidor de manera que se manejen las características existentes de Markdown, entonces se_cierra_ para su modificación.

Este principio tiene una relevancia particular para la programación orientada a objetos, donde el diseño de objetos puede ser extendido (a través de la herencia), pero evitaríamos diseñar objetos los cuales puedan cambiar su comportamiento existente de formas inesperadas.

Vea también:

- [Programación Orientada a Objetos](#por-hacer)
- [SOLID](#solid)

### Principio de Sustitución de Liskov

[El Principio de Sustitución de Liskov en Wikipedia](https://es.wikipedia.org/wiki/Principio_de_sustituci%C3%B3n_de_Liskov)

> Debe ser posible reemplazar un tipo con un subtipo, sin romper el sistema.

El tercero de los principios '[SOLID](#solid)'. Este principio establece que si un componente se basa en un tipo, entonces debe ser capaz de usar subtipos de ese tipo, sin que el sistema falle o tenga constancia de los detalles de que es un subtipo.

Como un ejemplo, imagina que tenemos un método el cual lee un documento XML desde una estructura la cual representa un fichero. Si el método usa un tipo base 'fichero', entonces cualquiera que derive de 'fichero' debe ser capaz de ser usado en la función. Si 'fichero' soporta la búsqueda inversa, y el parseador de XML usa esa función, y entonces el tipo derivado 'fichero de red' falla cuando intenta una búsqueda inversa, el tipo derivado 'fichero de red' violaría el principio.

Este principio tiene particular relevancia en programación orientada a objetos, donde la jerarquía de tipos debe ser modelada con cuidado para evitar confundir a los usuarios de un sistema.

Vea también:

- [Programación Orientada a Objetos](#por-hacer)
- [SOLID](#solid)

### Principio de Segregación de Interfaces

[El Principio de la Segregación de Interfaces en Wikipedia](https://es.wikipedia.org/wiki/Principio_de_segregaci%C3%B3n_de_la_interfaz)

> Ningún cliente debe ser forzado a depender de métodos que no use.

El cuarto de los principios de '[SOLID](#solid)'. Este principio establece que los consumidores de un componente no deben depender en funciones de ese componente que no estén empleando.

Como un ejemplo, imagina que tenemos un método el cual lee un documento XML de una estructura la cual representa un fichero. Este solo necesita leer bytes, moverse adelante y atrás en el fichero. Si este método necesita ser actualizado porque una característica no relacionada al fichero cambia (tal como una actualización al modelo de permisos usado para representar la seguridad del fichero), entonces el principio queda invalidado. Sería mejor para el fichero implementar una interfaz 'flujo-con-búsqueda' y emplearla para el lector XML.

El principio tiene particular relevancia en programación orientada a objetos, donde las interfaces, jerarquías y abstracciones de tipos son usados para [minimizar el acoplamiento](#por-hacer) entre los diferentes componentes. [La tipificación dinámica](#por-hacer) (más conocida como _Duck typing_ en inglés) es una metodología que fuerza este principio eliminando las interfaces explícitas.

Vea también:

- [Programación Orientada a Objetos](#por-hacer)
- [SOLID](#solid)
- [Tipificación dinámica](#por-hacer) (_Duck typing_)
- [Desacoplado](#por-hacer)

### Principio de Inversión de Dependencia

[El Principio de Inversión de Dependencia en Wikipedia (inglés)](https://en.wikipedia.org/wiki/Dependency_inversion_principle)

> Módulos de alto-nivel no deben depender en implementaciones de bajo nivel.

El quinto de los principios '[SOLID](#solid)'. Este principio establece que la orquestación de componentes del más alto nivel deben no tener conocimiento de los detalles de sus dependencias.

Como un ejemplo, imagina que tenemos un programa que lee metadatos de un sitio web. Asumimos que el componente principal pueda tener que saber acerca de un componente de descarga del contenido de la página web y luego un componente que pueda leer los metadatos. Si tenemos la inversión de dependenicas en mente, el componente principal dependerá solo de un componente abstracto el cual obtendrá los bytes de datos y luego un componente abstracto que será capaz de leer los metadatos del flujo de bytes. El componente principal no sabrá nada acerca de TCP/IP, HTTP, HTML, etc.

Este principio es complejo, puede ser visto como 'inverso' a las dependencias esperadas de un sistema (de ahí el nombre). En la práctica, esto también significa que se separa la orquestación de un componente y debe asegurarse la implementación correcta de los tipos abstractos que son empleados (e.g. en el ejemplo anterior, _algo_ debe aún proporcionar el componente de lectura de los metadatos un descargador de ficheros HTTP y un lector de etiquetas meta de HTML). Este entonces toca patrones tales como [Inversión de Control](#por-hacer) y [Inyección de Dependencias](#por-hacer).

Vea también:

- [Programación Orientada a Objetos](#por-hacer)
- [SOLID](#solid)
- [Inversión de Control](#por-hacer)
- [Inyección de Dependencias](#por-hacer)

### Principio DRY

[El Principio DRY en Wikipedia](https://es.wikipedia.org/wiki/No_te_repitas)

> Cada pieza de conocimiento debe tener una representación única, no ambigua y autoritaria dentro de un sistema.

DRY es el acrónimo en inglés para _Don't Repeat Yourself_ (No te repitas). Este principio se enfoca en ayudar a los desarrolladores a reducir las repeticiones de código y mantener la información en un único lugar y fue citado en 1999 por Andrew Hunt y Dave Thomas en el libro [The Pragmatic Developer](https://en.wikipedia.org/wiki/The_Pragmatic_Programmer) (El Desarrollador Pragmático).

> Lo contrario a DRY sería _WET_ (Write Everthing Twice, escribe todo dos veces o We Enjoy Typing, disfrutamos escribiendo)

En la práctica, si tienes el mismo trozo de información en dos (o más) sitios diferentes, puedes usar DRY para mezclarlo en uno solo y reusarlo en cualquier lugar que lo quieras/necesites.

Vea también:

- [The Pragmatic Developer](https://en.wikipedia.org/wiki/The_Pragmatic_Programmer)

### Principio KISS

[KISS en Wikipedia](https://es.wikipedia.org/wiki/Principio_KISS)

> Keep it simple, stupid (Mantenlo simple, estúpido)

El principio KISS establece que la mayoría de los sistemas funcionan mejor si se mantienen simples en lugar de complejos; por lo tanto, simplicidad debe ser el objetivo clave en el diseño y la complejidad innecesaria debe ser evitada. Originado en las fuerzas armadas de los Estados Unidos (U.S. Navy) en 1960, la frase ha sido asociada con la ingeniera aérea Kelly Johnson.

El principio es mejor ejemplificado por la historia de Johnson manejando un equipo de ingenieros de diseño de herramientas, con el desafío del jet aircraft ellos debían diseñar sobretodo que fuese reparable por un mecánico medio en el campo y en condiciones de combate con solo esas herramientas. De aquí el "estúpido" refiriéndose a la relación entre la forma en que las cosas se rompen y la sofisticación de las herramientas disponibles para repararlas, no las capacidades de los ingenieros en sí mismos.

Vea también:

- [Ley de Gall](#ley-de-gall)

### YAGNI

[YAGNI en Wikipedia](https://es.wikipedia.org/wiki/YAGNI)

Este es un acrónimo para (en inglés) _**Y**ou **A**ren't **G**onna **N**eed **I**t_ o _No vas a necesitarlo_.

> Siempre implementar cosas cuando vayas a necesitarlas realmente, nunca cuando preveas que las necesitarás.
>
> ([Ron Jeffries](https://twitter.com/RonJeffries)) (XP co-fundador y autor del libro "Extreme Programming Installed")

Este principio de _Extreme Programming_ (XP) sugiere a los desarrolladores que deben solo implementar funcionalidad que es necesaria para los requisitos inmediatos y evitar los intentos de predecir el futuro implementando funcionalidades que podrían necesitarse luego.

Adherirse a este principio debe reducir la cantidad de código sin usar en la base de código y evitar tiempo y esfuerzo de ser malgastado en funcionalidades que no aportan valor.

Vea también:

- [Lista de lectura: Extreme Programming Installed](#lista-de-lectura)


### Las Falacias de la Computación Distribuida

[Las Falacias de la Computación Distribuida en Wikipedia](https://es.wikipedia.org/wiki/Falacias_del_c%C3%B3mputo_distribuido)

También conocidas como _Falacias de la Computación en Red_, las Falacias son una lista de conjeturas (o creencias) sobre la computación distribuida que pueden llevar a fallos en el desarrollo de software. Los supuestos son:

- La red es fiable
- La latencia es cero
- El ancho de banda es infinito
- La red es segura
- La topología no cambia
- Hay un único administrador
- El coste de transporte es cero
- La red es homogénea

Los cuatro primeros puntos fueron listados por [Bill Joy](https://es.wikipedia.org/wiki/Bill_Joy) y [Tom Lyon](https://twitter.com/aka_pugs) alrededor de 1991 y clasificados por primera vez por [James Gosling](https://es.wikipedia.org/wiki/James_Gosling) como las "Falacias de la Computación en Red". [L. Peter Deutsch](https://es.wikipedia.org/wiki/L._Peter_Deutsch) añadió la quinta, sexta y séptima falacias. A finales de los 90, Gosling añadió la octava.

El grupo se inspiró en lo que ocurría en ese momento dentro de [Sun Microsystems](https://es.wikipedia.org/wiki/Sun_Microsystems).

Estas falacias deberían considerarse con cuidado al diseñar código resiliente; asumir cualquiera de ellas puede llevar a una lógica defectuosa que no hace frente a las realidades y complejidades de los sistemas distribuidos.

Vea también:

- [Foraging for the Fallacies of Distributed Computing (Part 1) - Vaidehi Joshi en Medium (en inglés)](https://medium.com/baseds/foraging-for-the-fallacies-of-distributed-computing-part-1-1b35c3b85b53)

### El Principio de la Mínima Sorpresa

[El Principio de la Mínima Sorpresa en Wikipedia](https://es.wikipedia.org/wiki/Principio_de_la_m%C3%ADnima_sorpresa)

> Las personas son parte del sistema. El diseño debería ajustarse a la experiencia, las expectativas y los modelos mentales del usuario.
>
> Frans Kaashoek

Este principio propone que los sistemas y las interfaces deberían diseñarse de forma que las características y funcionalidades se descubran con facilidad y se correspondan con las expectativas de los usuarios. Las características que 'sorprenden' a los usuarios deberían desaconsejarse en favor de características que puedan razonarse de forma intuitiva a partir de patrones y prácticas existentes.

Hay muchos ejemplos en las interfaces de usuario, como el gesto de 'tirar hacia abajo' en una aplicación móvil para refrescar el contenido. Otro ejemplo son las herramientas de línea de comandos, donde existen muchos estándares sobre cómo se nombran los parámetros, qué parámetros comunes deberían estar disponibles, etc.

Vea también:

- [Convención sobre Configuración](#por-hacer)

## Lista de Lectura

Si has encontrado estos conceptos interesantes, puede que disfrutes estos libros:

- [Extreme Programming Installed - Ron Jeffries, Ann Anderson, Chet Hendrikson](https://www.goodreads.com/en/book/show/67834) - Covers the core principles of Extreme Programming.
- [El Mítico Hombre Mes](https://es.wikipedia.org/wiki/El_M%C3%ADtico_Hombre-Mes) - [The Mythical Man Month - Frederick P. Brooks Jr.](https://www.goodreads.com/book/show/13629.The_Mythical_Man_Month) - A classic volume on software engineering. [Brooks' Law](#brooks-law) is a central theme of the book.
- [Gödel, Escher, Bach: An Eternal Golden Braid - Douglas R. Hofstadter.](https://www.goodreads.com/book/show/24113.G_del_Escher_Bach) - This book is difficult to classify. [Hofstadter's Law](#hofstadters-law) is from the book.
- [The Dilbert Principle - Adam Scott](https://www.goodreads.com/book/show/85574.The_Dilbert_Principle) - A comic look at corporate America, from the author who created the [Dilbert Principle](#the-dilbert-principl).
- [The Peter Principle - Lawrence J. Peter](https://www.goodreads.com/book/show/890728.The_Peter_Principle) - Another comic look at the challenges of larger organisations and people management, the source of [The Peter Principle](#the-peter-principle).

## Por Hacer

¡Hola! Si llegaste aquí es porque hiciste clic en un enlace a un tema que aún no ha sido escrito, perdón por eso, ¡este es aún un trabajo en proceso!

Sé libre de [Abrir un _Issue_](https://github.com/manuel-rubio/hacker-laws/issues) para solicitar más detalles, o [abre una petición de cambio (_pull request_)](https://github.com/manuel-rubio/hacker-laws/pulls) para enviar tus definiciones propuestas acerca del asunto.
