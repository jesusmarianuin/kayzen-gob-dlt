# Conceptos de criptoeconomía en las fuentes de Aragon

Este documento recoge los conceptos de criptoeconomía que aparecen en las fuentes de Aragon, con la explicación que dan esas fuentes.

## Schelling game (juego de Schelling)

Las fuentes presentan un protocolo criptoeconómico pensado para llegar a consenso sobre cuestiones subjetivas que pueden tener efectos en un sistema puramente objetivo y determinista, como una blockchain pública. Al ser cuestiones subjetivas, ningún fallo puede parecer correcto a todos los observadores, porque cada uno las interpreta según sus propios sesgos y valores.

Por eso a los jurados no se les pide su opinión imparcial, como a un juez de un sistema legal tradicional, sino que voten el fallo que creen que votarán los demás jurados. Es la idea del Schelling point (punto de Schelling). El ejemplo de la fuente: dos personas tienen que encontrarse en Nueva York un día concreto sin forma de coordinarse. Probablemente las dos elegirían un sitio reconocible, como Times Square a mediodía, porque es la decisión racional más plausible que también tomaría la otra persona.

La fuente explica por qué el mecanismo tiene que plantearse así. Si se pidiera la opinión imparcial de cada uno, sería injusto penalizar a la minoría, que puede haber hecho bien su trabajo y simplemente no estar de acuerdo con el resto. Pero si no se penaliza a la minoría, los ataques serían gratis y el sistema no sería seguro.

Fuentes: [consideraciones criptoeconómicas de Aragon Court](../../../../aragon/aragon-court/docs/3-cryptoeconomic-considerations/readme.md), [mecanismo de Aragon Court](../../../../aragon/aragon-court/docs/1-mechanism/readme.md), [presentación de Aragon Court](../../../../aragon/aragon-court/readme.md)

## Slashing (recorte) y reparto de recompensas

Para incentivar el consenso, cada vez que se elige a un jurado para una disputa, una parte de los tokens que tiene en stake queda bloqueada hasta que la disputa termina. Los jurados que no votan el fallo de consenso pierden esos tokens bloqueados, es decir, sufren un slashing (recorte). Los que votan el fallo de consenso reciben las comisiones y una parte de los tokens recortados a los jurados de la minoría.

Si ningún jurado de una ronda votó el fallo final, los tokens se recortan igualmente y las comisiones de esa ronda se devuelven a la parte que apoyó el fallo final. También se penaliza al jurado que no compromete o no revela su voto dentro de plazo.

Fuentes: [mecanismo de Aragon Court](../../../../aragon/aragon-court/docs/1-mechanism/readme.md), [whitepaper de Aragon Network](../../../../aragon/whitepaper/README.md)

## Sybil attack (ataque Sybil) y peso por stake

En un protocolo permissionless (sin permisos), cualquier participante puede entrar y salir sin pedir autorización, así que hay que asumir que una misma entidad puede tener varias identidades a la vez.

Aragon Court parte de esa suposición: los participantes pueden hacer un Sybil attack (ataque Sybil) sin que eso afecte a la integridad del protocolo, porque lo que pesa en las decisiones es la cantidad de tokens activos, no el número de identidades. Quien tenga 50 tokens debería preferir, o al menos le debería dar igual, tenerlos todos activos en una sola identidad antes que repartir 10 tokens entre cinco identidades. La fuente describe por eso el sistema como un sistema de proof of stake (prueba de participación).

Fuente: [consideraciones criptoeconómicas de Aragon Court](../../../../aragon/aragon-court/docs/3-cryptoeconomic-considerations/readme.md)

## 51% attack (ataque del 51 %) y coste del ataque

Como en la mayoría de sistemas subjetivos en los que las decisiones se ponderan por stake, un cartel (cártel) que controle las decisiones de más del 50 % del stake activo puede atacar la integridad del sistema. De ahí se deduce que la seguridad depende de la market capitalization (capitalización de mercado) del token nativo.

Un cálculo ingenuo diría que basta con gastar el 51 % de la capitalización de mercado para hacerse con la mayoría. En la realidad no es así: comprar el 51 % de los tokens de una red casi siempre sale más caro que el 51 % de la capitalización inicial, sobre todo si hay poca liquidez y buena parte del suministro ya está en stake en manos de participantes honestos.

Además, el mecanismo protege a una minoría honesta frente a una toma hostil. Después de varias rondas de apelación, en las que el número de jurados, y con él el stake en juego, crece de forma geométrica, llega una ronda final en la que pueden votar todos los jurados activos poniendo en juego todos sus tokens. Si un ataque del 51 % tiene éxito, se bloquean las retiradas de todos los que votaron el fallo ganador en esa ronda final. Así los jurados honestos pueden salir y vender sus tokens antes de que los atacantes puedan retirar los suyos. El atacante debe contar con perder casi todo lo que gastó en comprar los tokens, lo que le obliga a pagar una cantidad desorbitada para influir en una sola disputa.

Fuente: [consideraciones criptoeconómicas de Aragon Court](../../../../aragon/aragon-court/docs/3-cryptoeconomic-considerations/readme.md)

## Stake-weighted sortition (sorteo ponderado por stake) y commit-reveal (compromiso y revelación)

Los jurados de cada disputa se eligen mediante un stake-weighted sortition (sorteo ponderado por stake): se sortean entre los jurados activos y la probabilidad de salir elegido es proporcional al stake activo de cada uno. Ponderar por stake es lo que da sybil resistance (resistencia a ataques Sybil) al sorteo.

Las fuentes asumen que los jurados pueden comunicarse fuera del protocolo. Para reducir la posibilidad de que un jurado copie sin más el voto de otros, el voto se hace con commit-reveal (compromiso y revelación), en dos fases. Primero, durante el periodo de compromiso, cada jurado envía un hash de su voto. Después, durante el periodo de revelación, muestra el voto. Si un jurado revela su voto antes de tiempo, cualquiera puede usar esa información para penalizarlo a cambio de una recompensa.

Fuentes: [whitepaper de Aragon Network](../../../../aragon/whitepaper/README.md), [consideraciones criptoeconómicas de Aragon Court](../../../../aragon/aragon-court/docs/3-cryptoeconomic-considerations/readme.md)

## Consenso eficiente con pocos participantes

El mecanismo intenta llegar a consenso con el mínimo número de jurados. Según la fuente, el número óptimo tiende a cero: la confianza en el tribunal es tan alta que su mera existencia desincentiva el mal comportamiento.

Por eso se sortea primero un grupo muy pequeño de jurados, de los que se espera el fallo que habría dado una votación por mayoría de todos los jurados activos. Así hay menos gente revisando el caso y las pruebas, y el sistema es más eficiente y barato. Como participan pocos, cualquier observador puede apelar y obtener un beneficio si el fallo acaba revirtiéndose. Cada apelación aumenta de forma geométrica el número de jurados de la siguiente ronda, hasta llegar a la votación final de todos los jurados activos.

Para que haya apelación, las dos partes tienen que depositar una garantía adicional. Si ninguna lo hace, el fallo provisional se da por definitivo, y si solo lo hace una, el fallo se resuelve a su favor. Al final, parte de esa garantía paga a los jurados y el resto compensa a la parte ganadora por haber arriesgado su depósito. Estos depósitos se pueden reunir entre varias personas, no tienen que venir de una sola.

Fuentes: [consideraciones criptoeconómicas de Aragon Court](../../../../aragon/aragon-court/docs/3-cryptoeconomic-considerations/readme.md), [whitepaper de Aragon Network](../../../../aragon/whitepaper/README.md)

## Futarchy (futarquía)

Una ronda final decidida por mayoría sigue siendo vulnerable a un ataque del 51 %, aunque sea muy caro. La alternativa que plantean las fuentes es la futarchy (futarquía): preguntar a un prediction market (mercado de predicción) qué fallo hará que el tribunal valga más en el futuro. Según la fuente, este mecanismo no se puede atacar con un 51 %, y los atacantes pueden esperar perder todo su dinero si hay participantes honestos que toman la otra posición del mercado para obtener beneficio.

Fuentes: [consideraciones criptoeconómicas de Aragon Court](../../../../aragon/aragon-court/docs/3-cryptoeconomic-considerations/readme.md), [mecanismo de Aragon Court](../../../../aragon/aragon-court/docs/1-mechanism/readme.md)

## Bonding curve (curva de vinculación) y curved staking (staking con curva)

El whitepaper describe un staking con curva inspirado en una token bonding curve (curva de vinculación de tokens). El contrato de staking usa el saldo depositado en cada momento para fijar un tipo de cambio entre el token y el stake que recibe el usuario. A diferencia de una bonding curve, el stake resultante no es un token transferible.

Este curved staking (staking con curva) anima a los jurados a participar pronto y a dar credibilidad a una instancia del tribunal. También permite desplegar varias instancias que compiten entre sí especializándose en tipos concretos de disputas.

Fuente: [whitepaper de Aragon Network](../../../../aragon/whitepaper/README.md)

## Incentivos de un sistema que funciona bien

Hacen falta comisiones para compensar a los jurados por su esfuerzo, su riesgo y el coste de oportunidad de su capital. El whitepaper explica que el mercado de resolución de disputas tiene una dinámica predator-prey (depredador-presa): la demanda de participar como jurado depende del volumen de disputas, y el volumen de disputas depende de que haya jurados honestos de forma fiable.

Si todo el mundo espera que el proceso sea fiable y justo, habrá menos disputas, o se resolverán en las primeras rondas, y el incentivo para ser jurado baja. Con menos incentivo hay menos stake, el tribunal parece menos fiable y aparecen más disputas y apelaciones. Dicho de otra forma: si los jurados solo cobraran cuando trabajan, al hacer muy bien su trabajo reducirían sus propios ingresos futuros, porque en un tribunal muy eficaz las partes pueden prever el resultado y no les compensa abrir disputas. Si los jurados se marchan, baja la capitalización de mercado del token y los ataques salen más baratos.

La solución que describen las fuentes es cobrar también de forma recurrente aunque no haya disputas. Hay dos tipos de comisión:

- Subscription fee (comisión de suscripción): la pagan de forma periódica quienes usan el tribunal como árbitro y se reparte entre todos los jurados activos en proporción a su stake. Los usuarios pasivos obtienen seguridad del tribunal aunque no lleguen a necesitarlo, y los jurados tienen unos ingresos previsibles.
- Dispute fee (comisión de disputa): se cobra cuando se abre una disputa o una apelación y solo se reparte entre los jurados elegidos que fallan a favor de la parte ganadora.

Fuentes: [whitepaper de Aragon Network](../../../../aragon/whitepaper/README.md), [consideraciones criptoeconómicas de Aragon Court](../../../../aragon/aragon-court/docs/3-cryptoeconomic-considerations/readme.md)

## Collateral (garantía) para proponer

En una organización donde las transferencias se aprueban por mayoría, un accionista minoritario puede temer que la mayoría decida liquidar la organización y dejarle fuera. Para evitarlo hace falta una restricción que pueda hacer cumplir cualquier individuo, no solo la mayoría.

Los proposal agreements (acuerdos de propuesta) cumplen esa función. Definen unas condiciones legibles por personas que toda propuesta debe respetar y obligan a quien propone a depositar un collateral (garantía) antes de que la propuesta pase a votación. Si alguien considera que una propuesta incumple las condiciones, puede abrir una disputa depositando una garantía equivalente y las comisiones de disputa. Si quien propuso no se defiende, su garantía pasa a quien abrió la disputa y la votación se cancela.

Fuentes: [whitepaper de Aragon Network](../../../../aragon/whitepaper/README.md), [mecanismo de Aragon Court](../../../../aragon/aragon-court/docs/1-mechanism/readme.md)

## Vote-escrow (bloqueo de voto)

La documentación de ve-governance describe la gobernanza vote-escrow (bloqueo de voto, ve) como un marco de gobernanza centrado en la tokenomics (economía del token). Su objetivo es mejorar la asignación de recursos, alinear los incentivos de los usuarios con el protocolo, premiar a quienes participan a largo plazo y crear un ecosistema activo. Para ello combina staking, poder de voto dinámico, emissions (emisiones) y bribes (sobornos). Es un modelo que se popularizó en DeFi y que premia a quien mantiene su stake a largo plazo con más poder de gobernanza.

Funciona así:

- Los usuarios bloquean tokens en un contrato de escrow (depósito en garantía).
- A cambio reciben veTokens, que representan su poder de voto.
- El poder de voto crece con la duración del bloqueo: cuanto más largo, más peso en la gobernanza.
- Con ese poder de voto se decide cómo se reparten los recursos del protocolo, normalmente hacia qué pools o iniciativas van las emisiones de incentivos.

Las decisiones se toman en epochs (épocas), ciclos de votación de duración fija. Los titulares de veTokens votan sobre gauges (medidores), que son las opciones que dirigen las emisiones, los incentivos o los ingresos del protocolo. Las recompensas se suelen repartir en proporción al poder de voto que recibe cada gauge. De forma opcional, una exit queue (cola de salida) fija esperas, bloqueos mínimos y comisiones para dejar de hacer staking.

Fuentes: [introducción a ve-governance](../../../../aragon/ve-governance/docs/modules/ROOT/pages/index.adoc), [presentación de ve-governance](../../../../aragon/ve-governance/README.md)

## Parámetros de un sistema vote-escrow (bloqueo de voto)

Las fuentes explican qué compromiso tiene cada parámetro al diseñar un sistema vote-escrow (bloqueo de voto):

- Max multiplier (multiplicador máximo), el impulso máximo por bloquear a largo plazo: si es muy grande favorece a las whales (ballenas), y si es muy pequeño reduce el incentivo.
- Max duration (duración máxima), el tiempo hasta alcanzar el multiplicador máximo: si es muy corto elimina el incentivo para mantener los tokens, y si es muy largo desanima a hacer staking.
- Warmup period (periodo de calentamiento), el tiempo que hay que esperar tras bloquear antes de poder votar: impide aprovecharse del momento en que se vota.
- Cooldown (periodo de enfriamiento), la espera antes de poder retirar: evita la manipulación de votos de última hora.
- Min lock (bloqueo mínimo): ayuda a evitar inestabilidad en la gobernanza.
- Exit fee (comisión de salida), un porcentaje que se cobra al retirar: desincentiva el short-term farming (farming a corto plazo).
- Epoch duration (duración de la época): con épocas cortas hay más trabajo de administración, y con épocas largas aparece la voter apathy (apatía de los votantes).

La comisión de salida puede ser dinámica: baja de forma lineal con el tiempo y premia con una comisión menor a quien espera más. La fuente lo describe como una incentive curve (curva de incentivos) suave que anima a tener paciencia sin quitar flexibilidad, para desincentivar las salidas anticipadas compensando a quien espera. Otra opción es un sistema por tramos, con una tasa de penalización por salir antes y una tasa normal después del periodo completo.

Por último, el depósito mínimo sirve para evitar griefing attacks (ataques de acoso), en los que alguien envía posiciones de cantidades ínfimas a grandes titulares para que agruparlas les resulte prohibitivamente caro.

Fuentes: [introducción a ve-governance](../../../../aragon/ve-governance/docs/modules/ROOT/pages/index.adoc), [especificación de la cola de salida dinámica](../../../../aragon/ve-governance/src/specs/DynamicExitQueue.spec.md), [especificación del escrow de voto](../../../../aragon/ve-governance/src/specs/VotingEscrowIncreasing_v1_2_0.spec.md)

## Governance token (token de gobernanza)

La documentación de los plugins describe un governance token (token de gobernanza) cuya emisión controla la DAO: el suministro nuevo se emite a través de la gobernanza, no por decisión de una cuenta individual. La DAO también puede congelar la emisión, un cambio de un solo sentido que sirve para comprometerse de forma creíble con un fixed supply (suministro fijo), y ese compromiso se ve en el propio token.

Cuando el token existente no se diseñó para gobernar, se puede envolver (wrapping): los titulares bloquean el token original y reciben a cambio un token con derecho de voto. Funciona, pero añade fricción, porque los titulares tienen que hacer ese paso para participar, y eso reduce la participación.

Fuente: [tokens de gobernanza](../../../../aragon/protocol-doc/plugins/token-voting-plugin/governance-tokens.md)
