# Conceptos de criptoeconomía en las fuentes de Ethereum

Conceptos de criptoeconomía que aparecen en la documentación de Ethereum, con la explicación que da la propia documentación. Cada concepto enlaza a la página de donde procede.

## Criptoeconomía

La criptoeconomía es el estudio de principios matemáticos y económicos para diseñar plataformas digitales seguras y fiables. Su objetivo es que todos los participantes sigan las reglas y reciban una recompensa por contribuir a la seguridad y al funcionamiento de la red.

Fuente: [glosario de ethereum.org](../../../../ethereum/ethereum-org-website/src/intl/en/glossary.json).

La investigación en economía se organiza en dos enfoques:

- Microeconomía: validar la seguridad de los mecanismos que dependen de incentivos económicos.
- Macroeconomía: analizar los flujos de valor entre protocolos, aplicaciones y usuarios.

Fuente: [página de investigación](../../../../ethereum/ethereum-org-website/public/content/community/research/index.md).

## Incentive compatibility (compatibilidad de incentivos)

Un sistema debe incentivar a quienes aportan información para que aporten información correcta. La incentive compatibility (compatibilidad de incentivos) implica dos propiedades:

- Attributability (atribuibilidad): permite vincular cada información con quien la proporcionó.
- Accountability (rendición de cuentas): ata a quien proporciona la información con lo que ha proporcionado, de modo que se le pueda recompensar o penalizar según su calidad.

Pagar a alguien por ser correcto no garantiza que sea honesto, y el problema crece a medida que aumenta el valor que depende de esa información.

Fuente: [página de oráculos](../../../../ethereum/ethereum-org-website/public/content/developers/docs/oracles/index.md).

## Votar o depositar sobre la exactitud de un dato

Los participantes votan o depositan tokens (stake) sobre la respuesta a una pregunta, y se toma como válida la respuesta que apoya la mayoría. Quien se aparta de la mayoría pierde sus tokens, que se reparten entre quienes dieron valores más correctos.

Exigir un depósito (bond) antes de aportar datos incentiva las respuestas honestas, porque se asume que los participantes son actores económicos racionales que buscan maximizar su beneficio. El depósito también protege frente a los ataques Sybil.

Este mecanismo no impide dos comportamientos:

- Freeloading (aprovecharse del trabajo ajeno): copiar la información de otros participantes.
- Lazy validation (validación perezosa): seguir a la mayoría sin verificar la información.

Fuente: [página de oráculos](../../../../ethereum/ethereum-org-website/public/content/developers/docs/oracles/index.md).

## Schelling point (punto de Schelling)

El Schelling point (punto de Schelling) es un concepto de teoría de juegos: varias entidades que no pueden comunicarse tienden a elegir por defecto la misma solución a un problema.

SchellingCoin fue una propuesta temprana basada en esta idea. Funciona así:

- N participantes envían el valor de un dato, por ejemplo el precio de un activo, junto con un depósito.
- Los valores se ordenan.
- Quien queda entre los percentiles 25 y 75 recibe una recompensa, y quien se aleja mucho de la mediana es penalizado.

Todos tienen el incentivo de dar la respuesta que darán los demás, y el único valor en el que muchos participantes pueden ponerse de acuerdo de forma realista es el obvio: la verdad.

Fuentes: [página de oráculos](../../../../ethereum/ethereum-org-website/public/content/developers/docs/oracles/index.md) y [whitepaper](../../../../ethereum/ethereum-org-website/public/content/whitepaper/index.md).

## Depósitos de seguridad y verificación aleatoria

Para crear un mercado de computación en el que cualquiera participe con su equipo, se pueden combinar verificaciones aleatorias con depósitos de seguridad, de modo que los nodos no puedan hacer trampa de forma rentable.

Fuente: [whitepaper](../../../../ethereum/ethereum-org-website/public/content/whitepaper/index.md).

## Sybil attack (ataque Sybil) y Sybil resistance (resistencia a ataques Sybil)

Un ataque Sybil consiste en que una persona engaña a un sistema haciéndole creer que es varias personas para aumentar su influencia. Las medidas anti-Sybil impiden que alguien se haga pasar por muchos usuarios a la vez y garantizan que cada usuario es una persona real y distinta.

La Sybil resistance (resistencia a ataques Sybil) mide cómo resiste un protocolo a este ataque. Proof-of-work y proof-of-stake protegen frente a él obligando a gastar mucha energía o a aportar mucha garantía (collateral). Estas protecciones son un freno económico a los ataques Sybil.

Fuentes: [glosario de ethereum.org](../../../../ethereum/ethereum-org-website/src/intl/en/glossary.json) y [página de mecanismos de consenso](../../../../ethereum/ethereum-org-website/public/content/developers/docs/consensus-mechanisms/index.md).

## Colusión y soborno

La colusión se define como "coordinarse para limitar la competencia abierta engañando, defraudando y confundiendo a otros". Puede tomar la forma de un actor malicioso que influye en una votación ofreciendo sobornos: Alicia recibe un soborno de Bob para votar la opción B aunque prefiere la opción A.

El soborno y la colusión limitan la eficacia de cualquier proceso que use el voto como mecanismo de señalización, sobre todo cuando los usuarios pueden demostrar qué votaron. Las consecuencias son importantes cuando los votos sirven para repartir recursos escasos.

Fuente: [página de zero-knowledge proofs](../../../../ethereum/ethereum-org-website/public/content/zero-knowledge-proofs/index.md).

Una técnica contra la colusión: cuando se demuestra una trampa, parte del depósito del tramposo se entrega a quien la denunció y otra parte se destruye. Así, si dos participantes se ponen de acuerdo para lanzar denuncias falsas entre ellos, pierden igualmente una parte importante del depósito.

Fuente: [página de optimistic rollups](../../../../ethereum/ethereum-org-website/public/content/developers/docs/scaling/optimistic-rollups/index.md).

## Griefing (ataque para causar daño)

Un ataque de griefing no beneficia directamente al atacante, pero causa daño a la víctima. Es habitual en los sistemas basados en fraud proofs (pruebas de fraude): la parte honesta tiene que responder a cada disputa, incluso a las falsas, o arriesgarse a perder sus fondos. El atacante puede abrir disputas una y otra vez y el coste de responderlas se acumula para la parte honesta.

Fuente: [página de state channels](../../../../ethereum/ethereum-org-website/public/content/developers/docs/scaling/state-channels/index.md).

## Seguridad criptoeconómica, coste de ataque y finalidad

Un sistema proof-of-stake es seguro desde el punto de vista criptoeconómico porque quien intente controlar la cadena tiene que destruir una cantidad enorme de valor. Un sistema de recompensas incentiva a los participantes a comportarse con honestidad, y las penalizaciones les desincentivan de actuar de forma maliciosa.

El coste de ataque es lo que el atacante tiene que reunir para influir en el consenso a su favor. En proof-of-stake es el valor del depósito que necesita acumular, y lo pierde al ser castigado. En proof-of-work es el coste del hardware y de la electricidad necesarios para superar al resto de mineros.

La finalidad criptoeconómica es la garantía de que un bloque no se puede revertir salvo que un atacante destruya una parte muy grande del valor depositado. Se opone a la finalidad probabilística, en la que no hay un estado explícito de bloque finalizado: simplemente es cada vez menos probable que un bloque se elimine a medida que envejece, y cada usuario decide cuándo se siente seguro.

Cuando un ataque supera las defensas criptoeconómicas, la última línea de defensa es la capa social (Layer 0): las personas de la comunidad que se coordinan para recuperar la cadena honesta.

Fuentes: [página de mecanismos de consenso](../../../../ethereum/ethereum-org-website/public/content/developers/docs/consensus-mechanisms/index.md), [comparativa entre proof-of-stake y proof-of-work](../../../../ethereum/ethereum-org-website/public/content/developers/docs/consensus-mechanisms/pos/pos-vs-pow/index.md), [preguntas frecuentes sobre proof-of-stake](../../../../ethereum/ethereum-org-website/public/content/developers/docs/consensus-mechanisms/pos/faqs/index.md) y [ataques y defensas en proof-of-stake](../../../../ethereum/ethereum-org-website/public/content/developers/docs/consensus-mechanisms/pos/attack-and-defense/index.md).

## Actores racionales y MEV

El maximal extractable value o MEV (valor máximo extraíble) es el valor máximo que se puede extraer de la producción de bloques, por encima de la recompensa y las comisiones, incluyendo, excluyendo o cambiando el orden de las transacciones.

Muchos proyectos DeFi (finanzas descentralizadas) dependen de actores económicamente racionales para funcionar. Por ejemplo, el arbitraje entre exchanges hace que los usuarios obtengan precios correctos, y los protocolos de préstamo necesitan liquidaciones rápidas para que los prestamistas cobren.

Fuentes: [glosario de ethereum.org](../../../../ethereum/ethereum-org-website/src/intl/en/glossary.json) y [página de MEV](../../../../ethereum/ethereum-org-website/public/content/developers/docs/mev/index.md).

## Tragedia de los comunes en las comisiones

Cada transacción impone a la red el coste de descargarla y verificarla, así que hace falta un mecanismo que evite el abuso, normalmente las comisiones. Dejar las comisiones al mercado parece atractivo, pero procesar transacciones no es realmente un mercado: quien decide incluir una transacción cobra la comisión, mientras que el coste de procesarla lo paga toda la red. Por eso es muy probable que aparezcan problemas de tragedia de los comunes.

Fuente: [whitepaper](../../../../ethereum/ethereum-org-website/public/content/whitepaper/index.md).

## Precio de reserva y tâtonnement (ajuste por tanteo)

Un precio de reserva es el precio mínimo que hay que pagar para participar. En el mecanismo de comisiones descrito, ese precio sube cuando la demanda supera un objetivo y baja cuando queda por debajo, y así el sistema alcanza un equilibrio. Este proceso de ajuste se llama tâtonnement (ajuste por tanteo).

Fuente: [página de gas](../../../../ethereum/ethereum-org-website/public/content/developers/docs/gas/index.md).

## Bienes públicos y financiación cuadrática

Los bienes públicos son cosas que todo el mundo puede usar gratis, como los parques o el aire limpio, y que alguien use no impide que otros las usen. Suelen proveerlos los gobiernos, porque las empresas normalmente no lo hacen al no poder cobrar fácilmente por su uso.

La financiación cuadrática (quadratic funding) es un modelo para financiar bienes públicos que hace que los proyectos con más financiación sean los que tienen más demanda única, es decir, los que mejoran la vida de más personas. Funciona así:

- Existe un fondo de contrapartida (matching pool) aportado por donantes.
- Se abre una ronda de financiación pública.
- Las personas señalan su interés por un proyecto donando algo de dinero.
- Al cerrar la ronda, el fondo se reparte y los proyectos con más demanda única reciben más.

Así, un proyecto con 100 donaciones de 1 dólar puede acabar recibiendo más que otro con una sola donación de 10.000 dólares.

Fuentes: [glosario de ethereum.org](../../../../ethereum/ethereum-org-website/src/intl/en/glossary.json) y [página de DeFi](../../../../ethereum/ethereum-org-website/public/content/defi/index.md).

## Mecanismos de voto y gobernanza

El voto cuadrático (quadratic voting) es un método en el que los votantes expresan no solo su preferencia, sino también la intensidad de esa preferencia.

El holographic consensus (consenso holográfico) es una forma de tomar decisiones en un grupo grande dejando que vote un grupo pequeño y representativo. El resto acepta la decisión mientras confíe en que el grupo pequeño ha hecho un buen trabajo.

Una DAO puede organizar la membresía, y con ella el derecho a voto, de tres formas:

- Por tokens: suele ser abierta a cualquiera; basta con tener el token para votar, y el token se puede comprar en un exchange o ganar aportando algo.
- Por participaciones (shares): para entrar hay que presentar una propuesta con una aportación; las participaciones dan voto y propiedad, y se puede salir en cualquier momento con la parte proporcional del fondo común.
- Por reputación: la reputación prueba la participación y da poder de voto; no se puede comprar, transferir ni delegar, solo ganar participando.

Fuentes: [glosario de ethereum.org](../../../../ethereum/ethereum-org-website/src/intl/en/glossary.json) y [página de DAO](../../../../ethereum/ethereum-org-website/public/content/dao/index.md).

## Dinero, oferta, emisión y quema

Una criptomoneda es un medio de intercambio protegido por un registro basado en blockchain. Un medio de intercambio es cualquier cosa ampliamente aceptada como pago por bienes y servicios.

Un activo con una oferta máxima fija, como los 21 millones de bitcoin, se suele describir como "oro digital": una reserva de valor (store of value) escasa y duradera. Frente a ella está la oferta dinámica, que aumenta con la emisión de nuevas unidades y disminuye con la quema.

La emisión (issuance) es el proceso de crear unidades que no existían antes. La quema (burning) es la destrucción de unidades existentes, que las saca de la circulación. El equilibrio entre emisión y quema determina si la oferta es inflacionaria (crece) o deflacionaria (se reduce).

Fuentes: [introducción a ether](../../../../ethereum/ethereum-org-website/public/content/developers/docs/intro-to-ether/index.md), [comparativa entre Ethereum y Bitcoin](../../../../ethereum/ethereum-org-website/src/intl/en/page-ethereum-vs-bitcoin.json), [oferta de ETH](../../../../ethereum/ethereum-org-website/public/content/what-is-ether/supply/index.md) y [efecto de The Merge en la emisión](../../../../ethereum/ethereum-org-website/public/content/roadmap/merge/issuance/index.md).

## Tokens

Un token es un bien virtual negociable definido en un smart contract (contrato inteligente).

Un sistema de tokens es, en el fondo, una base de datos con una sola operación: restar X unidades a A y dárselas a B, siempre que A tenga al menos X unidades y apruebe la operación. Los tokens pueden representar activos como dólares u oro, acciones, propiedades o cupones, o no tener relación con ningún valor externo y usarse como sistemas de puntos para incentivar.

Fuentes: [glosario de ethereum.org](../../../../ethereum/ethereum-org-website/src/intl/en/glossary.json) y [whitepaper](../../../../ethereum/ethereum-org-website/public/content/whitepaper/index.md).

## Stablecoins (monedas estables) según su mecanismo

Las stablecoins usan distintos métodos para mantener un valor estable:

- Respaldadas por dinero fiduciario: representan digitalmente una moneda tradicional como el dólar; se compran 1:1 y se pueden canjear con el emisor por la moneda original, que se guarda en reservas para respaldar su valor.
- Respaldadas por criptoactivos: su valor depende de una garantía en otro criptoactivo, que puede ser volátil, por lo que están sobrecolateralizadas.
- Respaldadas por metales preciosos: su precio está vinculado al de un recurso como el oro.
- Algorítmicas: no tienen respaldo; un algoritmo vende tokens si el precio cae por debajo del objetivo y emite tokens si lo supera, de modo que la cantidad en circulación cambia constantemente.

Fuente: [página de stablecoins](../../../../ethereum/ethereum-org-website/src/intl/en/page-stablecoins.json).
