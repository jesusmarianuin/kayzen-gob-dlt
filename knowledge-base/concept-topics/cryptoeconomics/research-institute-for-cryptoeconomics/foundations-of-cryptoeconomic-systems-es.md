# Fundamentos de los sistemas criptoeconómicos

*Foundations of Cryptoeconomic Systems* es un documento de trabajo del Research Institute for Cryptoeconomics de la Universidad de Economía de Viena.

- Autores: Shermin Voshmgir y Michael Zargham
- Colección: Working Paper Series / Institute for Cryptoeconomics / Interdisciplinary Research, vol. 1, núm. 1
- Publicado: 16/11/2019
- DOI: [10.57938/0d57c21f-6e9d-4e94-89ff-ec2d4d64583e](https://doi.org/10.57938/0d57c21f-6e9d-4e94-89ff-ec2d4d64583e)
- Referencia (APA): Voshmgir, S., & Zargham, M. (2019). Foundations of Cryptoeconomic Systems. Research Institute for Cryptoeconomics, WU Vienna. Working Paper Series / Institute for Cryptoeconomics / Interdisciplinary Research No. 1.
- Afiliaciones: Shermin Voshmgir es directora del Research Institute for Cryptoeconomics, Vienna University of Economics, Werlthandesplatz 2, 1020 Viena, Austria. Michael Zargham es CEO de BlockScience, 471 McAuley St, Oakland, CA, Estados Unidos.

Esta es la traducción completa al español del documento. Los términos técnicos de uso habitual en la industria se mantienen en inglés. La bibliografía se conserva en su idioma original.

## Resumen

Las redes blockchain y las redes criptoeconómicas similares son sistemas, y en particular sistemas complejos. Son redes adaptativas con dinámicas multiescalares en el espacio y en el tiempo. Las acciones individuales orientadas a un objetivo colectivo se incentivan mediante tokens con propósito. Estos tokens están dotados de mecanismos criptoeconómicos que permiten a una red descentralizada mantener al mismo tiempo una capa de estado universal, admitir la liquidación peer-to-peer e incentivar la acción colectiva. Estas redes proporcionan por tanto una infraestructura regulatoria crítica para la misión y para la seguridad de agentes autónomos en redes económicas sin confianza. También aportan un conjunto de datos rico y en tiempo real que refleja todas las actividades económicas de su sistema. Los avances de la ciencia de redes y de la ciencia de datos pueden aprovecharse para diseñar y analizar estos sistemas económicos de manera coherente con las mejores prácticas de la ingeniería de sistemas moderna. La investigación que cubra todos los aspectos de estas redes socioeconómicas necesita (i) un enfoque de sistemas complejos, (ii) investigación interdisciplinar y (iii) una combinación de métodos económicos y de ingeniería, que aquí llamamos ingeniería de sistemas económicos, para la regulación y el control de estos sistemas socioeconómicos. Este manuscrito sienta las bases de actividades de investigación posteriores que parten de estos supuestos, e incluye preguntas de investigación y metodologías concretas para el trabajo futuro en este campo.

## I. Introducción

La criptoeconomía es un campo emergente de juegos de coordinación económica en redes peer-to-peer protegidas criptográficamente. El término criptoeconomía fue acuñado de forma informal por la comunidad de desarrolladores. El primer registro es la cita de una charla de Vlad Zamfir en 2015 (Zamfir, 2015), que Vitalik Buterin formalizó más tarde de manera libre en entradas de blog y charlas (Buterin, 2017a), (Buterin, 2017b). El término ganó tracción en la comunidad de desarrolladores (Tomaino, 2017a) y también en la comunidad académica (Berg, Davidson and Potts, 2019), pero sigue sin estar bien definido, posiblemente porque se emplea en contextos distintos. Usar el mismo término en contextos distintos produce significados diferentes y fallos de comunicación cuando se intenta dar una definición de propósito general. Este artículo explora por qué el término «criptoeconomía» depende del contexto y propone definiciones complementarias micro, meso y macro. Estas definiciones dependientes del contexto se apoyan en las perspectivas que se exponen en el artículo sobre la naturaleza de los sistemas criptoeconómicos, como la Bitcoin Network, y sientan las bases para una investigación adicional en el área de los sistemas criptoeconómicos.

## II. Perspectiva de los sistemas complejos

![Figura 1. Los sistemas criptoeconómicos son sistemas socioeconómicos complejos](figures/figure-1-complex-systems.png)

*Figura 1. Los sistemas criptoeconómicos son sistemas socioeconómicos complejos.*

La teoría de sistemas (Bertalanffy, 1969) (Meadows, 2008) permite describir cualquier sistema por su estructura, su objetivo y su funcionamiento, así como por sus fronteras espaciales y temporales, incluidas sus interdependencias con el entorno (Moffatt and Kohler, 2008) (Parrott and Lange, 2013).

La teoría de sistemas complejos estudia las relaciones entre las partes del sistema, los comportamientos colectivos del sistema y el entorno de este (Nagel, 2012).

Los sistemas complejos se distinguen de otros sistemas en que el comportamiento del sistema no puede inferirse con facilidad a partir de los cambios de estado inducidos por los actores de la red (Parrott and Lange, 2013). Los enfoques de modelado que ignoran esa dificultad producen modelos que no sirven para modelar y dirigir esos sistemas.

Propiedades como la emergencia, la no linealidad, la adaptación, el orden espontáneo y los bucles de retroalimentación son típicas de los sistemas complejos (Bar-Yam, 2002). La investigación sobre sistemas complejos recibe aportaciones de dominios científicos muy variados, como matemáticas, biología, física, psicología, meteorología, sociología, economía e ingeniería (Parrott and Lange, 2013), que contribuyen todas a la ciencia de la complejidad, a través del análisis y de la síntesis: los procesos analíticos reducen los sistemas para entender mejor sus partes, mientras que la síntesis es necesaria para entender el todo como algo mayor que la suma de sus partes (Quine, 1951).

La teoría de sistemas puede aportar herramientas para analizar cómo las relaciones y dependencias entre las partes de un sistema criptoeconómico determinan propiedades a nivel de todo el sistema. Permite descubrir la dinámica, las restricciones, las condiciones y los principios de las redes criptoeconómicas, con el objetivo de entenderlas, modelarlas y dirigirlas.

Un sistema criptoeconómico como la Bitcoin Network puede describirse como una clase especial de sistema socioeconómico complejo que es dinámico, adaptativo y multiescalar. Las redes criptoeconómicas son dinámicas por el flujo de información y de activos a través de la red. Son adaptativas porque su comportamiento se ajusta en respuesta al entorno, de forma directa en el caso del controlador de dificultad de Bitcoin, o de forma más amplia a través de las decisiones de los operadores de nodos. Son multiescalares porque se especifican mediante protocolos locales pero se definen por sus propiedades a macroescala, como ocurre con la regla local de «no doble gasto» que garantiza una oferta de tokens conservada globalmente (Zargham, Zhang and Preciado, 2018). Su diseño exige un enfoque interdisciplinar sólido para desarrollar protocolos resilientes que tengan en cuenta las dinámicas espaciales y temporales de esas redes (Liaskos, Wang and Alimohammadi, 2019).

## III. Perspectiva interdisciplinar

Se ha identificado la investigación interdisciplinar como el método adecuado cuando (i) el objeto de estudio involucra sistemas complejos y cuando (ii) la pregunta de investigación no se limita a una única disciplina (Repko, 2008). La necesidad de un enfoque interdisciplinar para la investigación de sistemas complejos ha sido abordada por la Teoría General de Sistemas (Bertalanffy, 1969) y en particular por la Cibernética (Wiener, 1965), (Barkley Rosser, 2010). Economistas como Friedrich Hayek estuvieron influidos por la cibernética, campo interdisciplinar que aprovechaba los métodos de la teoría de sistemas disponibles en su época (Oliva, 2016), (Lange, 2014).

![Figura 2. Diagrama de Venn de las disciplinas relacionadas con la ingeniería de sistemas criptoeconómicos](figures/figure-2-disciplines.png)

*Figura 2. Diagrama de Venn de las disciplinas relacionadas con la ingeniería de sistemas criptoeconómicos.*

El proceso de investigación interdisciplinar suele ser heurístico, iterativo y reflexivo, y toma métodos de disciplinas concretas cuando procede. Está profundamente arraigado en las disciplinas, pero ofrece un correctivo a la forma disciplinar de generar conocimiento (Dezure, 1999), trascendiendo el conocimiento disciplinar mediante el proceso llamado integración (Repko, 2008). Las disciplinas se consideran fundacionales, pero también insuficientes para abordar problemas complejos, porque sacrifican la comprehensividad y descuidan preguntas de investigación importantes que caen fuera de sus fronteras. Dado que las redes blockchain y los sistemas criptoeconómicos similares aportan una infraestructura de gobernanza (Voshmgir, 2017) para la actividad socioeconómica, se necesita una simbiosis de investigación disciplinar e interdisciplinar para alcanzar la amplitud y la profundidad necesarias en los sistemas complejos (Repko, 2008).

El proceso de investigación incluye: (i) identificar las disciplinas relevantes, (ii) mapear las preguntas de investigación para identificar las partes disciplinares, (iii) reducir el número de disciplinas potencialmente relevantes, (iv) revisar la literatura de las disciplinas y de las preguntas relevantes, (v) adquirir competencia en las disciplinas relevantes, (vi) analizar los problemas y evaluar los hallazgos, (vii) integrar los hallazgos y crear un terreno común entre ellos (Repko, 2008).

Las disciplinas relevantes incluyen Investigación de Operaciones y Ciencias de la Gestión, Ingeniería Industrial y de Sistemas, IA, Teoría de Optimización y Control, Ciencias de la Computación y Criptografía, Psicología y Ciencia de la Decisión, Ciencias Políticas y Gobernanza, Filosofía, Derecho y Ética, así como Economía y Teoría de Juegos. La amplitud de disciplinas puede parecer arbitraria, pero en realidad las une un concepto central: la asignación de recursos. En particular, las redes criptoeconómicas coordinan y escalan las decisiones de asignación de recursos de participantes con preferencias, información y capacidades únicas. Los recursos sobre los que se decide incluyen (i) recursos físicos, como hardware y electricidad, (ii) recursos financieros, como tokens o dinero fiat, y (iii) recursos sociales, como la atención, por ejemplo la participación en la gobernanza, las contribuciones de código o el evangelismo. Concebir, diseñar y gobernar sistemas criptoeconómicos exige considerar estas preguntas:

- Quién puede tomar qué decisiones, en qué circunstancias, y ante quién responde de esas decisiones. Y cómo cambia esto con el tiempo.
- Cómo toman decisiones los individuos conociendo las reglas del sistema y con incertidumbre sobre las decisiones de los demás.
- Cómo se puede ingeniar un sistema para convertir la toma de decisiones individual en toma de decisiones colectiva, de forma que el sistema pueda interpretarse como una coordinación hacia un propósito compartido.

No sorprende que el sesgo disciplinar y la jerga disciplinar (Repko, 2008) sean retos que hay que superar en el proceso de investigación interdisciplinar. Abordar adecuadamente esta clase de retos en la investigación criptoeconómica será crucial para el avance del campo. La existencia de jerga disciplinar exige desarrollar un lenguaje común, una piedra de Rosetta (Gilbert, 1998) que facilite la comunicación entre disciplinas. La experiencia autoetnográfica de los autores muestra además que los miembros de equipos multidisciplinares necesitan métodos para facilitar la transferencia del estado de conocimiento entre investigadores de disciplinas distintas. Estas «actualizaciones del estado de conocimiento» requieren tiempo y esfuerzo y hacen el proceso de investigación más lento que en los entornos de investigación disciplinares.

## IV. Perspectiva de la evolución de la cooperación

Aunque la criptoeconomía es interdisciplinar por naturaleza, hasta ahora se ha desarrollado sobre todo en la comunidad de ciencias de la computación. Las suposiciones económicas y los métodos empleados en la mayoría de los protocolos existentes son bastante limitados en comparación con el cuerpo de literatura relevante existente. Queda mucho margen para incorporar métodos de diversas disciplinas económicas, que a menudo son interdisciplinares en sí mismas, como la economía política (ciencia política), la economía del comportamiento (psicología cognitiva) o el derecho mercantil (estudios jurídicos) (Voshmgir, 2019a). La idea, por ejemplo, de que la coordinación de un sistema criptoeconómico deriva del puro interés propio de los actores individuales es una conjetura que, aunque útil como narrativa, difícilmente es factual. El Dilema del Minero (Eyal, 2015) implica que las pools de minería observadas se romperían bajo un comportamiento puramente egoísta. Los argumentos matemáticos y de teoría de juegos sobre las redes criptoeconómicas se basan en los resultados canónicos sobre la evolución de la cooperación en un prisionero iterado (Axelrod and Hamilton, 1981), (Rapoport, Chammah and Orwant, 1965). Estos resultados demuestran que la coordinación es posible (condición suficiente) en presencia de actores egoístas, no que sea «solo posible» (condición necesaria) en presencia de actores egoístas. Por tanto, es perfectamente posible, y de hecho más probable, que los sistemas criptoeconómicos existan como resultado de una mezcla de estrategias, también llamadas normas, como plantea el trabajo más reciente sobre la evolución de la cooperación (Yamamoto et al., 2017), (Peters and Adamou, 2019). El prisionero iterado es una aproximación de un fenómeno social complejo (Axelrod, 1997), y la investigación continuada ha aportado ideas adicionales sobre conceptos como la reciprocidad indirecta (Nowak, 2006) y los meta-incentivos (Okada et al., 2015), directamente relevantes para el estudio de la criptoeconomía en la medida en que se ve como la ingeniería de incentivos que hace que las normas cooperativas sean resistentes a la invasión de las egoístas en las redes criptoeconómicas. En la literatura sobre la evolución de la cooperación se aplican métodos teóricos, computacionales y empíricos al estudio de poblaciones de agentes que toman decisiones individuales según ciertas estrategias, con énfasis en las propiedades no evidentes que surgen a nivel de sistema y en cómo esas propiedades inducen cambios en el comportamiento futuro.

## V. Perspectiva multiescalar

Se observa que los sistemas económicos suelen tener propiedades que no son atribuibles directamente a los agentes, los procesos y las políticas que los componen. Entender las propiedades emergentes como derivadas de las relaciones entre agentes, procesos y políticas exige la perspectiva multiescalar. De la síntesis de estas perspectivas sobre los sistemas multiescalares se obtiene una fórmula básica para formular modelos económicos prácticos, mostrada en la Figura 3. Todo modelo requiere supuestos sobre las propiedades de sus partes constituyentes y supuestos sobre el entorno o el sistema mayor en el que está integrado. Traducido en términos económicos, el modelo del sistema mayor aporta el contexto macroeconómico y los modelos de las partes constituyentes aportan las bases microeconómicas.

![Figura 3. Las bases microeconómicas y el contexto macroeconómico forman juntos la base de un modelo multiescalar necesario para capturar los efectos entre escalas habituales en los sistemas complejos](figures/figure-3-micro-meso-macro.png)

*Figura 3. Las bases microeconómicas y el contexto macroeconómico forman juntos la base de un modelo multiescalar necesario para capturar los efectos entre escalas habituales en los sistemas complejos.*

Aplicar una perspectiva multiescalar a los sistemas económicos no es una idea nueva. La han abordado implícitamente representantes de la Escuela Austriaca de Economía, y también otras escuelas heterodoxas, como la Economía de la Complejidad (Foster, 2005), (Montuori, 2005), (Bateson et al., 1989) y la Economía Ecológica (Common and Stagl, 2005), (Schumacher, 2011). La Economía Ecológica nació motivada por la ecología y no por la teoría de sistemas, pero también criticó las insuficiencias del canon económico ortodoxo para tratar la dinámica compleja que surge cuando hay efectos de interacción entre partes y todo, con especial atención a la actividad humana como parte del mundo natural. Una idea aceptada de forma amplia, aunque reciente, en la macroeconomía, la Crítica de Lucas (Lucas, 1976), aborda explícitamente los efectos de retroalimentación entre el comportamiento a microescala y a macroescala. La necesidad de representaciones multiescalares se confirma además en la Economía Evolucionista (Dopfer, Foster and Potts, 2004) y en la práctica estándar de la ingeniería de sistemas (Hamelin, Walden and Krueger, 2010).

Gracias a la perspectiva multiescalar se pueden estudiar fenómenos entre escalas como la emergencia, como muestra la Figura 4. «La emergencia (...) se refiere a la aparición de estructuras, patrones y propiedades nuevos y coherentes durante el proceso de autoorganización en los sistemas complejos. Los fenómenos emergentes se conceptualizan como ocurriendo en el nivel macro, en contraste con los componentes y procesos del nivel micro de los que surgen.» (Goldstein, 1999).

![Figura 4. Retroalimentación multiescalar: en las redes criptoeconómicas el comportamiento a nivel de sistema emerge del comportamiento a nivel de agente que responde a reglas e incentivos implementados como parte del diseño de la política criptoeconómica](figures/figure-4-multiscale-feedback.png)

*Figura 4. Retroalimentación multiescalar: en las redes criptoeconómicas el comportamiento a nivel de sistema emerge del comportamiento a nivel de agente que responde a reglas e incentivos implementados como parte del diseño de la política criptoeconómica.*

La emergencia cierra el bucle de retroalimentación de las actividades macro, meso y micro: los responsables de política miden fenómenos a nivel macro, deciden nuevas políticas a nivel meso, implementan esas políticas impactando el comportamiento de los agentes a nivel micro, lo que a su vez genera efectos sistémicos que solo se pueden medir a nivel macro. Un ejemplo de retroalimentación multiescalar en la Bitcoin Network es la interacción entre el juego de proof-of-work que juegan los agentes (mineros) y la propia Bitcoin Network. Al introducir un bucle de retroalimentación que corrige la dificultad[^1] y mantiene el tiempo de bloque de diez minutos, el sistema mismo pasa a formar parte del juego. Una forma de ver este juego a macroescala es como un juego de dos jugadores entre los mineros como población y la red misma. Los mineros como colectivo tienen su espacio de acciones definido por el hashpower total aportado, y el espacio de acciones de la red es fijar la dificultad. Aunque todos los mineros saben qué estrategia está jugando la red, el hecho de que siguen jugando un juego a microescala entre ellos conduce a aumentos de hashpower pese a que objetivamente es más caro que aportar menos hashpower para las mismas recompensas de bloque predeterminadas. Este ejemplo muestra la necesidad de modelos multiescalares para los sistemas criptoeconómicos, porque ni el juego a microescala entre las entidades que ejecutan nodos, ni el juego a macroescala entre la Bitcoin Network y los mineros es suficiente para caracterizar la dinámica del sistema.

[^1]: Para compensar el aumento de la velocidad del hardware y el interés variable por ejecutar nodos a lo largo del tiempo, la dificultad de proof-of-work se determina mediante una media móvil que apunta a un número medio de bloques por hora. Si se generan demasiado rápido, la dificultad aumenta (Nakamoto, 2008).

## VI. Perspectiva de la ciencia de redes

Un sistema criptoeconómico es un tipo de sistema complejo que se puede representar mediante componentes que interactúan y forman colectivamente una red. Informalmente, una red es un grupo o sistema de personas o cosas interconectadas. La definición matemática formal de una red es un grafo G = {V, E} formado por un conjunto de vértices V y un conjunto de aristas E contenido en V × V. Las aristas son simplemente pares de vértices, y cuando el orden de los vértices importa, la arista (i, j) se dice dirigida de i a j. Aplicar la teoría de grafos al estudio de redes sociales y económicas se llama ciencia de redes, y por tanto es relevante para analizar y modelar los sistemas criptoeconómicos.

A medida que las redes crecen, el número de relaciones entre entidades supera rápidamente al número de entidades de la red (Dorogovtsev and Mendes, 2004). Además, la topología de la propia red puede influir de forma significativa en los procesos que se desarrollan dentro de ella (Newman, 2010) (Boccaletti et al., 2006). Las interacciones entre las partes del sistema, incluidos los comportamientos de los agentes, y entre el sistema y su entorno, a menudo producen propiedades emergentes inesperadas, lo que en la práctica exige alguna forma de gobernanza humana para las redes criptoeconómicas (Voshmgir, 2019a). Un sistema criptoeconómico como una red blockchain es un multigrafo, porque tiene distintos tipos de vértices y de aristas, e incluye mapas de etiquetado para vértices y aristas. Según el tipo de red, los vértices pueden ser: (i) nodos, software de computación y comunicaciones en la red peer-to-peer; (ii) accounts, direcciones de la red financiera; (iii) entities, identidades de personas y organizaciones en una red socioeconómica off-chain. Los tipos de vértices se describen en la Tabla 1.

Tipos de vértices y definiciones en el sistema Bitcoin:

- Entity: identidad única off-chain de una persona u organización.
- Account: dirección on-chain controlable mediante una clave privada.
- Node: software y hardware que participan en una red peer-to-peer.

*Tabla 1. Tipos de vértices y definiciones en el sistema Bitcoin.*

Las aristas se leen como aristas dirigidas de la columna a la fila:

- Entity → Entity: mantiene una relación con
- Account → Entity: controla las claves de
- Node → Entity: opera
- Account → Account: transfiere fondos a
- Account → Node: envía recompensas a
- Node → Node: es par de

*Tabla 2. Tipos de aristas y definiciones, leídas como aristas dirigidas de la columna a la fila.*

Una red criptoeconómica consta de tres redes interconectadas: (i) la red de computación y comunicaciones, compuesta por nodos que usan un protocolo peer-to-peer para validar transacciones minando nuevos bloques; (ii) la red financiera, compuesta por direcciones de Bitcoin que pueden firmar transacciones y transferir fondos; y (iii) la red socioeconómica off-chain, que representa a las personas y organizaciones que controlan los tokens de la red financiera y operan los nodos de la red de computación y comunicaciones. La Tabla 2 resume los tipos de aristas. Esta jerarquía de capas de redes es coherente con las estrategias de descomposición de la optimización (Chiang et al., 2007), que aportan una base formal a las economías de red verticalmente integradas. En las redes blockchain, la estructura de datos de la capa base cuenta con garantías criptográficas, pero no representa un ledger legible por humanos; hace falta una representación formal del mapeo al espacio de estados para elevar los datos desde su hash space hasta el registro de accounts, que es lo que se reconoce como un ledger (Shorish, 2018).

## VII. Los tokens como estado del sistema

Los tokens representan parte del estado de cualquier sistema criptoeconómico y pueden verse como su unidad atómica. El estado universal es un conjunto único de datos (el ledger) gestionado colectivamente por todos los nodos de la red. Los tokens son la representación del estado individualizado de un sistema económico, incluido un derecho concreto a cambiar el estado del sistema. La existencia de un estado universal (Voshmgir, 2019a) hace que los tokens sean probables y duraderos, y es la solución al problema del doble gasto (Nakamoto, 2008) de los valores digitales en redes públicas. La existencia de tokens en general y de tokens digitales en particular no es nueva. Los sistemas criptoeconómicos, en cambio, aportan una infraestructura pública que permite emitir y gestionar tokens a una fracción de los costes de transacción (Voshmgir, 2019a). La velocidad con la que se despliegan los sistemas criptoeconómicos y sus aplicaciones tokenizadas es un indicador de la penetración de la tecnología y de sus aplicaciones (Filippova, 2019). Los tokens, como unidad atómica de estado, pueden hacer visibles todas las actividades socioeconómicas. No está claro si, y cuándo, la tokenización de todas las actividades económicas se volverá factible.

Los asset tokens y los access-right tokens (Voshmgir, 2019a) representan sistemas de negocio y de gobernanza que están en gran medida bien comprendidos, y se pueden categorizar como «sistemas de tokens simples». Pueden modelarse y dirigirse con las herramientas reduccionistas existentes, que explican los sistemas en términos de sus partes constituyentes y de las interacciones individuales entre ellas (Lipset, 1980), reduciendo los sistemas, a menudo aunque no siempre, a la suma de sus partes (Ruse, 2005).

Los tokens con propósito son tokens programados para dirigir la acción colectiva automatizada de actores autónomos de una red pública hacia un objetivo colectivo, sin intermediarios (Voshmgir, 2019b). Representan «sistemas de tokens complejos» y requieren un enfoque de sistemas complejos (Foster and Metcalfe, 2012) (Kurtz and Snowden, 2003) para ser modelados. Los tokens con propósito que habilitan sistemas de tokens complejos se distinguen de los sistemas simples en que cierran el bucle, de modo que el sistema se vuelve autónomo y no lo dirige una sola institución.

Los sistemas de tokens simples requieren sobre todo «ingeniería legal», que definimos como la intersección de los sistemas de información y los estudios jurídicos, y que aborda cómo hacer que estos casos de uso tokenizados cumplan la normativa. Los sistemas de tokens complejos requieren sobre todo «ingeniería de sistemas económicos», que definimos en la intersección de los sistemas de información y la economía, incluida la economía política y otros dominios de ciencias sociales afines. La ingeniería de sistemas económicos puede apoyarse en la ingeniería de sistemas (Sage, 1992), (Blanchard and Fabrycky, 1990), (Novikov, 2016), pero trata preguntas de investigación que modelan y dirigen el comportamiento agregado de los agentes, lo que nos sitúa en el campo emergente de la ingeniería de sistemas complejos (Bar-Yam, 2003) (Rhodes and Hastings, n.d.).

## VIII. Perspectiva unificadora de la criptoeconomía

Los sistemas criptoeconómicos son redes socioeconómicas complejas definidas por (i) actores individuales autónomos, (ii) políticas económicas embebidas en software y (iii) propiedades emergentes que surgen de las interacciones de esos actores según las reglas definidas por ese software. Una definición completa de la criptoeconomía incluye por tanto tres niveles de análisis: (i) micro-fundacional, relativo a los comportamientos a nivel de agente; (ii) meso-institucional, relativo a la fijación de políticas y la gobernanza; y (iii) macro-observable, relativo a la medición y el análisis de las métricas a nivel de sistema.

Las características «micro-fundacionales» de los sistemas criptoeconómicos se expresan habitualmente en términos de teoría algorítmica de juegos en la literatura de ciencias de la computación (Nisan et al., 2007) y de diseño de mecanismos en la literatura económica (Hurwicz and Reiter, 2006). El diseño de mecanismos se llama a veces teoría de juegos inversa, porque se refiere a construir juegos para producir comportamientos concretos en los agentes. El consenso de Nakamoto es un mecanismo criptoeconómico diseñado para dar un equilibrio que haga que una red pública y permissionless sea resistente a los ataques. Un ataque sería cualquier violación de las reglas de transición de estado codificadas en el protocolo; un ataque de ese tipo es el doble gasto. El consenso de Nakamoto combina herramientas criptográficas con incentivos económicos que hacen que el coste económico de actuar mal sea desproporcionado respecto al beneficio de hacerlo (Voshmgir, 2019a). Los mecanismos proof-of-stake aportan argumentos de teoría de juegos equivalentes para la seguridad de la red. La mayoría de las definiciones actuales de criptoeconomía se centran en este nivel de análisis y modelado (Buterin, 2017a), (Buterin, 2017b) (Tomaino, 2017a).

No obstante, el nivel de seguridad depende mucho de cómo reaccionan las personas a los incentivos económicos, que a su vez han sido objeto de estudio en economía (Voshmgir, 2019a); la seguridad de la red es una propiedad emergente a nivel macro. Los «macro-observables» son métricas o propiedades de todo el sistema que pueden informar la toma de decisiones de los participantes. Los macro-observables suelen incluir indicadores de desempeño que influyen en las decisiones de gobernanza a nivel meso-institucional, y también medidas que pueden influir en la percepción y por tanto en el comportamiento a nivel micro-fundacional. Además de la seguridad, los macro-observables más estudiados son la capitalización de mercado, el precio (Shorish, 2019), (Cong, Li and Wang, 2019) y la estabilidad del precio. Estas propiedades macro se integran en el bucle de retroalimentación de la gobernanza a nivel meso.

Las características «meso-institucionales» abarcan la toma de decisiones y la determinación de objetivos, basadas en los macro-observables y que requieren bases micro-fundacionales. Este nivel se apoya en la ciencia política, el derecho, la gobernanza y la economía para diseñar los procesos de dirección de las comunidades, algo que algunos llaman criptoeconomía institucional (Berg, Davidson and Potts, 2019). El diseño ético y la gobernanza informada de los sistemas criptoeconómicos residen en el nivel meso-institucional y requieren entender tanto las bases micro-fundacionales como los macro-observables, y las relaciones entre ambos.

Los niveles de análisis de la criptoeconomía (nota *):

- Macro (nota a)
  - Perspectiva económica: resultados globales.
  - Perspectiva de gobernanza: medición de los objetivos de política.
  - Perspectiva de diseño: métricas de desempeño.
  - Referencia en Bitcoin: estabilidad, seguridad, etc.
- Meso (nota b)
  - Perspectiva económica: dinámica institucional.
  - Perspectiva de gobernanza: fijación de los objetivos de política.
  - Perspectiva de diseño: metas de desempeño.
  - Referencia en Bitcoin: gobernanza informal (nota †).
- Micro (nota c)
  - Perspectiva económica: fundamentos del protocolo.
  - Perspectiva de gobernanza: implementación de los incentivos.
  - Perspectiva de diseño: propiedades afirmadas.
  - Referencia en Bitcoin: consenso de Nakamoto.

*Tabla 3. La criptoeconomía.*

Notas de la Tabla 3:

- \*: La criptoeconomía relaciona tres capas de interacción, o niveles de análisis, que definen las características de los dominios micro-fundacional, meso-institucional y macro-observable.
- a: Los macro-observables son propiedades globales del sistema que informan la toma de decisiones a nivel meso-institucional y aportan retroalimentación a los participantes, indicadores de desempeño y medidas que pueden impactar las propiedades micro-fundacionales.
- b: Las características meso-institucionales abarcan la toma de decisiones y la determinación de objetivos, basadas en las bases micro-fundacionales y que las requieren. El diseño de mecanismos usado en Economía informa a instituciones, organizaciones y equipos.
- c: Las características micro-fundacionales son especificaciones de supuestos con una expresión natural en el diseño de mecanismos tal como se usa en Ciencias de la Computación.
- †: La gobernanza informal es una forma de gobernanza descentralizada en la que los cambios del protocolo se hacen localmente por participantes individuales que operan nodos de la red peer-to-peer, y solo tienen efecto si la mayoría de los participantes los adopta. En el caso del consenso de Nakamoto esa mayoría se mide en hashpower.

## IX. Líneas de investigación

Partiendo de los supuestos expuestos en este artículo, los sistemas criptoeconómicos aportan una infraestructura institucional que facilita un amplio rango de interacciones socioeconómicas. El espacio de diseño de esta infraestructura incluye patrones de interacción nuevos gracias a los protocolos peer-to-peer y a su soporte de la dependencia de estado mediante tokens. La investigación sobre el análisis y el diseño de sistemas criptoeconómicos es necesariamente interdisciplinar. Apoyándose en otra investigación interdisciplinar, el trabajo futuro incluye, entre otros, estos temas: (a) tokens con propósito, (b) economías dirigidas por datos, (c) ética de los algoritmos de decisión como infraestructura social, (d) aplicación de la ciencia social computacional a los sistemas criptoeconómicos, (e) aplicación de la ingeniería de sistemas ciberfísicos al diseño y análisis criptoeconómico.

### A. Tokens con propósito

El «proof-of-work» de Bitcoin (Nakamoto, 2008) introdujo un mecanismo de incentivo para que los actores de la red gestionen colectivamente un ledger distribuido de forma veraz, recompensándolos con tokens de la red que se acuñan al «demostrar» una conducta concreta. La idea de alinear los incentivos de una tribu de actores anónimos mediante un token de la red introdujo un nuevo tipo de infraestructura pública que es autónoma, autosostenible y resistente a ataques (Voshmgir, 2019b). Estas redes representan por tanto una infraestructura económica producida y consumida colectivamente. Esta infraestructura económica común puede verse como un commons cuyo diseño y gobernanza deberían seguir los principios de Ostrom (Ostrom, 1990). Si hay una elección óptima subyacente que se descubre mediante un proceso social, hay cierta esperanza de que ese óptimo pueda aprenderse a través de un proceso de consenso (Jadbabaie et al., 2012). Sin embargo, es más realista adoptar un punto de vista policéntrico en el que no existe un único óptimo social, y por tanto es importante tomar una visión más amplia de la elección social (Arrow, 2012) (Ostrom, 2000) antes de emprender el diseño de un token con propósito. Al fin y al cabo, cualquier elección del objetivo de coordinación es una elección subjetiva. Suponiendo que se pueda definir un objetivo común, el diseñador de tokens codificaría ese objetivo como una función de coste y buscaría la estabilidad dinámica alrededor de un resultado de coste mínimo a lo largo del tiempo, como se hace con los juegos de potencial dinámico (Candogan, Ozdaglar and Parrilo, 2013), la robótica de swarm (Gazi and Passino, 2003) y las formaciones de vehículos (Olfati-Saber and Murray, 2002). En todos los casos el objetivo de diseño es una emergencia fuerte alrededor de algún objetivo (Klein et al., 2001). También es posible concebir el proceso de selección del objetivo como un consenso dinámico (Kia et al., 2019). De forma general, el diseño de tokens con propósito vive en la frontera de la economía del comportamiento y la coordinación descentralizada dinámica en sistemas multiagente, que conecta con la economía institucional (Coase, 1998) y en particular con la economía de plataformas (Rochet and Tirole, 2003).

![Figura 5. Bucle de retroalimentación de la gobernanza de los sistemas criptoeconómicos](figures/figure-5-governance-loop.png)

*Figura 5. Bucle de retroalimentación de la gobernanza de los sistemas criptoeconómicos.*

### B. Sistemas económicos dirigidos por datos

Los sistemas criptoeconómicos aportan datos casi en tiempo real de la actividad económica on-chain, y pueden gobernar derechos de acceso o aportar pruebas relacionadas con datos almacenados off-chain. El avance de los métodos de aprendizaje automático e identificación de sistemas en la última década ha aumentado nuestra capacidad de crear modelos nuevos y útiles en una gran variedad de aplicaciones (Jordan and Mitchell, 2015), y en particular en el contexto de la economía (Mullainathan and Spiess, 2017). Esto permite por primera vez dirigir estas economías casi en tiempo real y aplicar un nivel de cibernética aplicada que antes no era posible. Además, aumenta la precisión del modelado y de la medición necesarios para dirigir esas economías. El resultado es un proceso regulatorio dirigido por datos, como muestra la Figura 5.

Los avances de los modelos de machine learning (Jordan and Mitchell, 2015) son consecuencia del crecimiento de la economía digital, que captura una gran cantidad de datos económicos. Esos datos están en gran medida controlados por grandes empresas tecnológicas que operan servicios de plataforma, sujetos a menudo a sesgos algorítmicos (Garcia, 2016), (Lewis and Westlund, 2015), (Sætra, 2019), (Von Foerster, 2003). La naturaleza stateful de los sistemas criptoeconómicos tiene el potencial de devolver el control de los datos a los usuarios de estas plataformas, si se considera la privacidad desde el diseño en el modelado de los sistemas criptoeconómicos y de sus aplicaciones (Voshmgir, 2019a).

### C. Ética y gobernanza de los algoritmos de decisión en sistemas sociales

Los supuestos programados en los protocolos criptoeconómicos pueden ser sesgados y serán objeto de una línea de estudios éticos sobre cómo se comportan los sistemas criptoeconómicos asociados a lo largo del tiempo. Todos los algoritmos se diseñan a partir de modelos; los modelos son siempre reducciones de la realidad basadas en supuestos, y por tanto deben juzgarse por su utilidad para unos fines (Box, 1976). Esto centra la atención en los supuestos embebidos en los modelos y en los efectos que esos supuestos tienen sobre las personas. Las comunidades de diseño de machine learning y de sistemas criptoeconómicos comparten la necesidad de abordar preguntas éticas sobre los efectos sociossistémicos del diseño y la implementación de algoritmos (Orlikowski and Scott, 2015). Diseñar o gobernar algoritmos que toman decisiones exige una teoría de la justicia, como el velo de ignorancia de Rawls (Rawls, 1958) (Heidari et al., 2018). No se puede esperar que la justicia emerja de agentes puramente egoístas, porque la justicia impone una restricción a la conducta de búsqueda de beneficio (Kahneman, Knetsch and Thaler, 1986). Por tanto, hace falta un código de ética para los diseñadores de algoritmos, como el que existe en otras disciplinas de ingeniería (Pugh, 2009).

Además, es importante señalar que la gobernanza de datos (Soares, 2015) no es lo mismo que la gobernanza del protocolo. La gobernanza de datos se refiere a gestionar los derechos de leer, escribir o manipular datos. Las economías de datos emergentes respetan mucho regulaciones como el Reglamento General de Protección de Datos (Voigt and Von dem Bussche, 2017), y por tanto no se puede simplemente almacenar información privada o sensible en un ledger público donde no se pueda borrar. La gobernanza de datos sí puede abordarse mediante automatización de procesos de negocio (Ter Hofstede et al., 2009) con smart contracts (Christidis and Devetsikiotis, 2016) que codifican los derechos de leer, escribir o manipular datos mencionados, almacenados con otras tecnologías criptográficas como tablas hash distribuidas con dirección de contenido (Benet, 2014). El federated learning (Bonawitz et al., 2017) (Geyer, Klein and Nabi, 2017) es un área de investigación en crecimiento, pero su implementación práctica se ve dificultada por los requisitos éticos y regulatorios de garantías de preservación de la privacidad (Ahmad, Stoyanov and Lovat, 2019).

### D. Ciencia social computacional

La ciencia social computacional (Johnson and Lux, 2011) es una rama de la investigación interdisciplinar especialmente relevante para los sistemas criptoeconómicos: la rama de las ciencias sociales que usa enfoques computacionales para estudiar los fenómenos sociales (Cioffi-Revilla, 2016). La ciencia social computacional moderna está mucho más ligada a la economía del comportamiento y a la ciencia de datos, donde la estadística computacional avanzada se combina con redes sociales, dinámica de mercados y más (Easley and Kleinberg, 2010), (Jackson, 2008). El creciente poder de la computación ha llevado a algunos a llamar a la ciencia computacional «un nuevo tipo de ciencia» (Wolfram, 2002). Este paradigma está respaldado por una epistemología computacional emergente (Kelly, 2000) (Blum and Blum, 1975) (Chaitin, 2011). Es precisamente en el contexto de los sistemas complejos donde los resultados contraintuitivos son habituales, y los métodos computacionales exponen los imprevistos antes de que puedan causar un daño irreparable (Forrester, 1971) (Merton, 1936). Los métodos computacionales en sistemas criptoeconómicos combinan herramientas de ciencia de datos con dinámica de sistemas y modelos basados en agentes para explorar la relación entre el comportamiento de los agentes y el diseño del protocolo (Zhang, Zargham and Preciado, 2019). La combinación de datos, teoría y computación es coherente con los métodos de la econofísica (Lux, 2009) y la economía de la ergodicidad (Peters and Adamou, 2018), aunque en el caso de la criptoeconomía el volumen y la precisión de los datos disponibles para el backtesting de modelos son mayores.

### E. Ingeniería de sistemas ciberfísicos

En el campo de la ingeniería, especialmente para sistemas ciberfísicos a gran escala, el diseño asistido por ordenador es práctica estándar (Baheti and Gill, 2011) (Rajkumar et al., 2010). La National Science Foundation de Estados Unidos define un sistema ciberfísico (CPS) como un mecanismo controlado o monitorizado por algoritmos basados en ordenador, estrechamente integrado con Internet y sus usuarios. En los sistemas ciberfísicos, los componentes físicos y software están profundamente entrelazados, cada uno operando en distintas escalas espaciales y temporales, mostrando múltiples y distintas modalidades de comportamiento, e interactuando entre sí de muchas formas que cambian con el contexto (NSF, 2010), (Lee, 2006).

Los ejemplos de sistemas ciberfísicos existentes incluyen las redes eléctricas y los sistemas de transporte a gran escala, que comparten la propiedad de que el comportamiento de actores humanos no controlados puede crear condiciones indeseables o incluso inseguras de maneras totalmente contraintuitivas. Una crítica habitual a esta analogía es la presencia de atacantes, pero esa es una preocupación común en la literatura de CPS (Cardenas et al., 2009), (Barreto et al., 2014). En la práctica, el diseño, la operación y la gobernanza de sistemas de esta escala se realizan mediante modelos computacionales llamados gemelos digitales (Grieves and Vickers, 2017) (Uhlemann, Lehmann and Steinhilper, 2017), también estrechamente relacionados con la práctica de la ingeniería de sistemas basada en modelos (Estefan et al., 2007). La ingeniería de sistemas basada en modelos se ha aplicado antes a los sistemas multiagente (DeLoach, Wood and Sparkman, 2001) (Fallah et al., 2010), y la relación entre las redes criptoeconómicas y los sistemas ciberfísicos ya se ha observado en la literatura (Bahga and Madisetti, 2016).

La metodología de ingeniería de sistemas (Hamelin, Walden and Krueger, 2010) aplicada a los sistemas ciberfísicos se apoya en un compuesto de métodos teóricos, computacionales y empíricos (Banerjee et al., 2011), y se basa así en la tradición de la economía experimental (Roth, 2002) (Kagel and Roth, 2016). Un camino natural es tratar los sistemas criptoeconómicos como sistemas ciberfísicos y abordarlos con la diligencia que un ingeniero debe dedicar a cualquier infraestructura pública (Hou et al., 2015). Como en otros sistemas complejos ingenierizados, la gobernanza informada exige herramientas especializadas y experiencia, de modo que incluso cuando los sistemas de gobernanza son policéntricos, las partes responsables de la gobernanza responden ante el público al que sirven (Walch, 2015) (Ostrom, 2010). Para ello, es necesario desarrollar una perspectiva holística de los sistemas criptoeconómicos que relacione los protocolos implementados localmente, la respuesta comportamental a esos mecanismos y las propiedades sistémicas que de ellos emergen.

## Referencias

Las referencias se mantienen en su idioma original.

- Ahmad, Omer F., Danail Stoyanov, and Laurence B. Lovat. 2019. "Barriers and Pitfalls for Artificial Intelligence in Gastroenterology: Ethical and Regulatory issues." Techniques in Gastrointestinal Endoscopy, 150636.
- Arrow, Kenneth J. 2012. Social choice and individual values. Vol. 12, Yale university press.
- Axelrod, Robert. 1997. The complexity of cooperation: Agent-based models of competition and collaboration. Vol. 3, Princeton University Press.
- Axelrod, Robert, and William D Hamilton. 1981. "The evolution of cooperation." science, 211(4489): 1390–1396.
- Baheti, Radhakisan, and Helen Gill. 2011. "Cyber-physical systems." The impact of control technology, 12(1): 161–166.
- Bahga, Arshdeep, and Vijay K Madisetti. 2016. "Blockchain platform for industrial internet of things." Journal of Software Engineering and Applications, 9(10): 533.
- Banerjee, Ayan, Krishna K Venkatasubramanian, Tridib Mukherjee, and Sandeep Kumar S Gupta. 2011. "Ensuring safety, security, and sustainability of mission-critical cyber–physical systems." Proceedings of the IEEE, 100(1): 283–299.
- Barkley Rosser, J. 2010. "How complex are the Austrians?" In What is so Austrian about Austrian Economics?. 165–179. Emerald Group Publishing Limited.
- Barreto, C., J. Giraldo, Á. A. Cárdenas, E. Mojica-Nava, and N. Quijano. 2014. "Control Systems for the Power Grid and Their Resiliency to Attacks." IEEE Security Privacy, 12(6): 15–23.
- Bar-Yam, Yaneer. 2002. "General features of complex systems." Encyclopedia of Life Support Systems (EOLSS), UNESCO, EOLSS Publishers, Oxford, UK, 1.
- Bar-Yam, Yaneer. 2003. "When systems engineering fails-toward complex systems engineering." Vol. 2, 2021–2028, IEEE.
- Bateson, Gregory, et al. 1989. The individual, communication, and society: Essays in memory of Gregory Bateson. Cambridge University Press.
- Benet, Juan. 2014. "Ipfs-content addressed, versioned, p2p file system." arXiv preprint arXiv:1407.3561.
- Berg, C., S. Davidson, and J. Potts. 2019. Understanding the Blockchain Economy: An Introduction to Institutional Cryptoeconomics. New horizons in institutional and evolutionary economics series, Edward Elgar Publishing.
- Bertalanffy, Ludwig von. 1969. "General system theory: Foundations, development, applications."
- Blanchard, Benjamin S, and Wolter J Fabrycky. 1990. Systems engineering and analysis. Vol. 4, Prentice Hall Englewood Cliffs, NJ.
- Blum, Lenore, and Manuel Blum. 1975. "Toward a mathematical theory of inductive inference." Information and Control, 28(2): 125–155.
- Boccaletti, S., V. Latora, Y. Moreno, M. Chavez, and D.U. Hwang. 2006. "Complex Networks: Structure and Dynamics." Physics Reports, 424(4): 175–308.
- Bonawitz, Keith, Vladimir Ivanov, Ben Kreuter, Antonio Marcedone, H Brendan McMahan, Sarvar Patel, Daniel Ramage, Aaron Segal, and Karn Seth. 2017. "Practical secure aggregation for privacy-preserving machine learning." 1175–1191, ACM.
- Box, George EP. 1976. "Science and statistics." Journal of the American Statistical Association, 71(356): 791–799.
- Buterin, Vitalik. 2017a. "The Meaning of Decentralization."
- Buterin, Vitalik. 2017b. "Introduction to Cryptoeconomics."
- Candogan, Ozan, Asuman Ozdaglar, and Pablo A Parrilo. 2013. "Dynamics in near-potential games." Games and Economic Behavior, 82: 66–90.
- Cardenas, Alvaro, Saurabh Amin, Bruno Sinopoli, Annarita Giani, Adrian Perrig, Shankar Sastry, et al. 2009. "Challenges for securing cyber physical systems." Vol. 5.
- Chaitin, Gregory J. 2011. Metaphysics, metamathematics and metabiology. World Scientific, Singapore.
- Chiang, M., S.H. Low, A.R. Calderbank, and J.C. Doyle. 2007. "Layering as optimization decomposition: A mathematical theory of network architectures." Proceedings of the IEEE, 95(1): 255–312.
- Christidis, Konstantinos, and Michael Devetsikiotis. 2016. "Blockchains and smart contracts for the internet of things." Ieee Access, 4: 2292–2303.
- Cioffi-Revilla, Claudio. 2016. "Bigger Computational Social Science: Data, Theories, Models, and Simulations–Not Just Big Data." Theories, Models, and Simulations–Not Just Big Data (May 24, 2016).
- Coase, Ronald. 1998. "The new institutional economics." The American Economic Review, 88(2): 72–74.
- Common, Michael, and Sigrid Stagl. 2005. Ecological Economics: An Introduction. Cambridge University Press.
- Cong, Lin William, Ye Li, and Neng Wang. 2019. "Tokenomics: Dynamic adoption and valuation." Becker Friedman Institute for Research in Economics Working Paper, (2018-49): 2018–15.
- DeLoach, Scott A, Mark F Wood, and Clint H Sparkman. 2001. "Multiagent systems engineering." International Journal of Software Engineering and Knowledge Engineering, 11(03): 231–258.
- Dezure, Deborah. 1999. "Interdisciplinary teaching and learning." Teaching excellence: toward the best in the academy, 10(3): 1–2.
- Dopfer, K., J. Foster, and J Potts. 2004. "Micro-Meso-Macro." Journal of Evolutionary Economics, Springer–Verlag.
- Dorogovtsev, Sergei N, and José F. Mendes. 2004. "The shortest path to complex networks." arXiv preprint cond-mat/0404593.
- Easley, D., and J. Kleinberg. 2010. Networks, Crowds, and Markets. Vol. 8, Cambridge University Press.
- Estefan, Jeff A, et al. 2007. "Survey of model-based systems engineering (MBSE) methodologies." Incose MBSE Focus Group, 25(8): 1–12.
- Eyal, Ittay. 2015. "The miner's dilemma." 89–103, IEEE.
- Fallah, Yaser P, ChingLing Huang, Raja Sengupta, and Hariharan Krishnan. 2010. "Design of cooperative vehicle safety systems based on tight coupling of communication, computing and physical vehicle dynamics." 159–167, ACM.
- Filippova, E. 2019. "Empirical Evidence and Economic Implications of Blockchain as a General Purpose Technology." 1–8.
- Forrester, Jay W. 1971. "Counterintuitive behavior of social systems." Technological Forecasting and Social Change, 3: 1–22.
- Foster, John. 2005. "From simplistic to complex systems in economics." Cambridge Journal of Economics, 29(6): 873–892.
- Foster, John, and J. Stan Metcalfe. 2012. "Economic emergence: An evolutionary economic perspective." Journal of Economic Behavior & Organization, 82(2): 420–432. Emergence in Economics.
- Garcia, Megan. 2016. "Racist in the machine: The disturbing implications of algorithmic bias." World Policy Journal, 33(4): 111–117.
- Gazi, Veysel, and Kevin M Passino. 2003. "Stability analysis of swarms." IEEE transactions on automatic control, 48(4): 692–697.
- Geyer, Robin C, Tassilo Klein, and Moin Nabi. 2017. "Differentially private federated learning: A client level perspective." arXiv preprint arXiv:1712.07557.
- Gilbert, Lewis E. 1998. "Disciplinary breadth and interdisciplinary knowledge production." Knowledge, Technology & Policy, 11(1-2): 4–15.
- Goldstein, Jeffrey. 1999. "Emergence as a Construct: History and Issues." Emergence, 1(1): 49–72.
- Grieves, Michael, and John Vickers. 2017. "Digital twin: Mitigating unpredictable, undesirable emergent behavior in complex systems." In Transdisciplinary perspectives on complex systems. 85–113. Springer.
- Hamelin, R Douglas, David D Walden, and Michael E Krueger. 2010. "4.4.2 incose systems engineering handbook v3.2: Improving the process for se practitioners." Vol. 20, 532–541, Wiley Online Library.
- Heidari, Hoda, Claudio Ferrari, Krishna Gummadi, and Andreas Krause. 2018. "Fairness behind a veil of ignorance: A welfare analysis for automated decision making." 1265–1276.
- Hou, Yunfei, Yunjie Zhao, Aditya Wagh, Longfei Zhang, Chunming Qiao, Kevin F Hulme, Changxu Wu, Adel W Sadek, and Xuejie Liu. 2015. "Simulation-based testing and evaluation tools for transportation cyber–physical systems." IEEE Transactions on Vehicular Technology, 65(3): 1098–1108.
- Hurwicz, L., and S. Reiter. 2006. Designing Economic Mechanisms. Cambridge University Press.
- Jackson, M.O. 2008. Social and Economic Networks. Princeton University Press.
- Jadbabaie, Ali, Pooya Molavi, Alvaro Sandroni, and Alireza Tahbaz-Salehi. 2012. "Non-Bayesian social learning." Games and Economic Behavior, 76(1): 210–225.
- Johnson, Neil, and Thomas Lux. 2011. "Financial systems: Ecology and economics." Nature, 469(7330): 302.
- Jordan, Michael I, and Tom M Mitchell. 2015. "Machine learning: Trends, perspectives, and prospects." Science, 349(6245): 255–260.
- Kagel, John H, and Alvin E Roth. 2016. The handbook of experimental economics. Vol. 2, Princeton university press.
- Kahneman, Daniel, Jack L Knetsch, and Richard H Thaler. 1986. "Fairness and the assumptions of economics." Journal of business, S285–S300.
- Kelly, Kevin T. 2000. "The logic of success." Philosophy of science today, 11–38.
- Kia, S. S., B. Van Scoy, J. Cortes, R. A. Freeman, K. M. Lynch, and S. Martinez. 2019. "Tutorial on Dynamic Average Consensus: The Problem, Its Applications, and the Algorithms." IEEE Control Systems Magazine, 39(3): 40–72.
- Klein, Mark, Hiroki Sayama, Peyman Faratin, and Yaneer Bar-Yam. 2001. "What complex systems research can teach us about collaborative design." 5–12, IEEE.
- Kurtz, Cynthia F, and David J Snowden. 2003. "The new dynamics of strategy: Sense-making in a complex and complicated world." IBM systems journal, 42(3): 462–483.
- Lange, Oskar. 2014. Introduction to economic cybernetics. Elsevier.
- Lee, Edward A. 2006. "Position Paper for NSF Workshop On Cyber-Physical Systems: Research Motivation, Techniques and Roadmap."
- Lewis, Seth C, and Oscar Westlund. 2015. "Big data and journalism: Epistemology, expertise, economics, and ethics." Digital journalism, 3(3): 447–466.
- Liaskos, S., B. Wang, and N. Alimohammadi. 2019. "Blockchain Networks as Adaptive Systems." 139–145.
- Lipset, D. 1980. Gregory Bateson: The Legacy of a Scientist. Prentice-Hall.
- Lucas, Robert E. 1976. "Econometric policy evaluation: A critique." Carnegie-Rochester Conference Series on Public Policy, 1: 19–46.
- Lux, Thomas. 2009. "Applications of statistical physics in finance and economics."
- Meadows, Donella H. 2008. Thinking in systems: A primer. chelsea green publishing.
- Merton, Robert K. 1936. "The Unanticipated Consequences of Purposive Social Action." American Sociological Review, 1(6): 894–904.
- Moffatt, Sebastian, and Niklaus Kohler. 2008. "Conceptualizing the built environment as a social–ecological system." Building research & information, 36(3): 248–268.
- Montuori, Alfonso. 2005. "Gregory Bateson and the promise of transdisciplinarity." Cybernetics & Human Knowing, 12(1-2): 147–158.
- Mullainathan, Sendhil, and Jann Spiess. 2017. "Machine learning: an applied econometric approach." Journal of Economic Perspectives, 31(2): 87–106.
- Nagel, Thomas. 2012. Mind and Cosmos: Why the Materialist Neo-Darwinian Conception of Nature Is: Why the Materialist Neo-Darwinian Conception of Nature is Almost Certainly False. Oxford University Press USA.
- Nakamoto, Satoshi. 2008. "Bitcoin: A Peer-to-Peer Electronic Cash System." [https://bitcoin.org/bitcoin.pdf](https://bitcoin.org/bitcoin.pdf), Accessed: 2015-07-01.
- Newman, M. E. 2010. Networks: An Introduction. Oxford University Press.
- Nisan, Noam, Tim Roughgarden, Eva Tardos, and Vijay V Vazirani. 2007. Algorithmic game theory. Cambridge university press.
- Novikov, Dmitry. 2016. "Systems Theory and Systems Analysis. Systems Engineering." Vol. 47, 39–44.
- Nowak, Martin A. 2006. "Five rules for the evolution of cooperation." science, 314(5805): 1560–1563.
- NSF. 2010. "Cyber-Physical Systems Program Solicitation."
- Okada, Isamu, Hitoshi Yamamoto, Fujio Toriumi, and Tatsuya Sasaki. 2015. "The Effect of Incentives and Meta-incentives on the Evolution of Cooperation." PLOS Computational Biology, 11(5): 1–17.
- Olfati-Saber, Reza, and Richard M. Murray. 2002. "Distributed Cooperative Control Of Multiple Vehicle Formations Using Structural Potential Functions." IFAC Proceedings Volumes, 35(1): 495–500. 15th IFAC World Congress.
- Oliva, Gabriel. 2016. "The road to servomechanisms: the influence of Cybernetics on Hayek from the sensory order to the social order." In Research in the History of Economic Thought and Methodology. 161–198. Emerald Group Publishing Limited.
- Orlikowski, Wanda, and Susan V Scott. 2015. "The algorithm and the crowd: Considering the materiality of service innovation."
- Ostrom, Elinor. 1990. Governing the commons: The evolution of institutions for collective action. Cambridge university press.
- Ostrom, Elinor. 2000. "Collective action and the evolution of social norms." Journal of economic perspectives, 14(3): 137–158.
- Ostrom, Elinor. 2010. "Beyond markets and states: polycentric governance of complex economic systems." American economic review, 100(3): 641–72.
- Parrott, Lael, and Holger Lange. 2013. "An introduction to complexity science." In Managing Forests as Complex Adaptive Systems. 31–46. Routledge.
- Peters, Ole, and Alexander Adamou. 2018. Ergodicity Economics. London Mathematical Laboratory.
- Peters, Ole, and Alexander Adamou. 2019. "An evolutionary advantage of cooperation."
- Pugh, E. W. 2009. "Creating the IEEE Code of Ethics." 1–13.
- Quine, Willard V. 1951. "Main trends in recent philosophy: Two dogmas of empiricism." The philosophical review, 20–43.
- Rajkumar, Ragunathan, Insup Lee, Lui Sha, and John Stankovic. 2010. "Cyber-physical systems: the next computing revolution." 731–736, IEEE.
- Rapoport, Anatol, Albert M Chammah, and Carol J Orwant. 1965. Prisoner's dilemma: A study in conflict and cooperation. Vol. 165, University of Michigan press.
- Rawls, John. 1958. "Justice as fairness." The philosophical review, 67(2): 164–194.
- Repko, Allen F. 2008. Interdisciplinary research: Process and theory. Sage.
- Rhodes, Donna, and Daniel Hastings. n.d. "The Case for Evolving Systems Engineering as a Field within Engineering Systems."
- Rochet, Jean-Charles, and Jean Tirole. 2003. "Platform competition in two-sided markets." Journal of the european economic association, 1(4): 990–1029.
- Roth, Alvin E. 2002. "The economist as engineer: Game theory, experimentation, and computation as tools for design economics." Econometrica, 70(4): 1341–1378.
- Ruse, Michael. 2005. "Models in Science." In The Oxford companion to philosophy, ed. Ted Honderich. OUP Oxford.
- Sætra, Henrik Skaug. 2019. "The tyranny of perceived opinion: Freedom and information in the era of big data." Technology in Society, 59: 101155.
- Sage, A. P. 1992. "Environment, rationality perspectives, and coordination structures for decision aiding in complex distributed organizational systems." 874–879 vol.1.
- Schumacher, Ernst Friedrich. 2011. Small is beautiful: A study of economics as if people mattered. Random House.
- Shorish, Jamsheed. 2018. "Blockchain State Machine Representation." SocArXiv.
- Shorish, Jamsheed. 2019. "Hedonic pricing of cryptocurrency tokens." Digital Finance.
- Soares, Sunil. 2015. The chief data officer handbook for data governance. Mc Press.
- Ter Hofstede, Arthur HM, Wil MP Van der Aalst, Michael Adams, and Nick Russell. 2009. Modern Business Process Automation: YAWL and its support environment. Springer Science & Business Media.
- Tomaino, Nick. 2017a. "Cryptoeconomics 101."
- Uhlemann, Thomas H-J, Christian Lehmann, and Rolf Steinhilper. 2017. "The digital twin: Realizing the cyber-physical production system for industry 4.0." Procedia Cirp, 61: 335–340.
- Voigt, Paul, and Axel Von dem Bussche. 2017. "The eu general data protection regulation (gdpr)." A Practical Guide, 1st Ed., Cham: Springer International Publishing.
- Von Foerster, Heinz. 2003. "Ethics and second-order cybernetics." In Understanding understanding. 287–304. Springer.
- Voshmgir, Shermin. 2017. "Disrupting governance with blockchains and smart contracts." Strategic Change, 26(5): 499–509.
- Voshmgir, Shermin. 2019a. Token Economy: How Blockchains and Smart Contracts Revolutionize the Economy. Vol. 1, BlockchainHub.
- Voshmgir, Shermin. 2019b. What is Token Economy? Vol. 1, O'Reilly Media, Inc.
- Walch, Angela. 2015. "New York University Journal of Legislation and Public Policy." New York University Journal of Legislation and Public Policy, 18: 837.
- Wiener, Norbert. 1965. Cybernetics or Control and Communication in the Animal and the Machine. Vol. 25, MIT press.
- Wolfram, Stephen. 2002. A new kind of science. Vol. 5, Wolfram media Champaign, IL.
- Yamamoto, Hitoshi, Isamu Okada, Satoshi Uchida, and Tatsuya Sasaki. 2017. "A norm knockout method on indirect reciprocity to reveal indispensable norms." Scientific reports, 7: 44146.
- Zamfir, Vlad. 2015. "What is Cryptoeconomics."
- Zargham, Michael, Zixuan Zhang, and Victor Preciado. 2018. "A State-Space Modeling Framework for Engineering Blockchain-Enabled Economic Systems." [https://arxiv.org/pdf/1807.00955.pdf](https://arxiv.org/pdf/1807.00955.pdf): ArXiv.org.
- Zhang, Z., M. Zargham, and V. Preciado. 2019. "On Modeling Blockchain-Enabled Economic Networks as Stochastic Dynamical Systems." [Forthcoming]: Springer.
