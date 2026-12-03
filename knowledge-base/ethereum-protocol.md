# Protocolo de Ethereum

En la administración vemos que se usan muchas redes basadas en [Besu](https://docs.besu-eth.org/), pero tenemos que entender que Besu es un cliente de Ethereum. Por eso es tan importante entender su protocolo.

Aunque una red basada en [Besu](https://docs.besu-eth.org/) es una red diferente, con su configuración o startup particular, tenemos que entender la diferencia entre red y protocolo.

Pero antes... ¿por qué Ethereum es tan importante? Porque tenemos que comprender que es el referente mundial en redes blockchain basadas en [smart contracts](smart-contracts.md). Fue la primera en llevar los smart contracts de propósito general a gran escala, sigue siendo la que más valor concentra en finanzas descentralizadas (DeFi) y su máquina virtual, la EVM, la han adoptado gran parte de las redes. Y algo más importante, es un protocolo curtido en mil batallas, probado y atacado de muchas formas, y siempre ha salido adelante. Por eso no debemos tener dudas sobre cuál es el protocolo de referencia en smart contracts.

Tenemos que aclarar que cuando hablamos de una red blockchain como Ethereum, hablamos del protocolo y de la propia red operativa. El protocolo es la especificación, las normas, que en un principio fueron llevadas a un documento formal llamado [yellow paper de Ethereum](https://ethereum.org/developers/tutorials/yellow-paper-evm/) y que hoy se mantienen al día en las especificaciones de [ejecución](https://github.com/ethereum/execution-specs) y de [consenso](https://github.com/ethereum/consensus-specs), para que clientes como Besu las puedan seguir. La red es la red de nodos P2P, lo que los usuarios pueden operar: ejecutando sus propios nodos, enviando transacciones o desplegando smart contracts. En Ethereum, cada nodo de esa red no es un único programa: combina un cliente de ejecución, como Besu o Geth, que procesa las transacciones y los smart contracts, y un cliente de consenso, como Prysm o Lighthouse, que acuerda los bloques con el resto de la red. Lo vemos en detalle en [las capas de un nodo](#las-capas-de-un-nodo-ejecución-consenso-y-validación).

Si te preguntas dónde está el consenso, si Besu es solo de ejecución, en las redes privadas como las de la administración el propio Besu hace también el consenso, con protocolos integrados como [QBFT](https://besu.hyperledger.org/private-networks/how-to/configure/consensus/qbft), sin necesitar un segundo cliente.

Sí queremos hablar sobre Ethereum como red, no solo como protocolo, para entender cómo funciona. Ethereum es el primer computador de propósito general con estado distribuido del mundo, muy lento, pero muy seguro. Así es como lo definen.

Ethereum nació para cubrir una necesidad que Bitcoin no cubría, pero eso no significa que Bitcoin tenga un error de diseño. Bitcoin es simple a propósito: tiene que ser una red trustless y muy segura, cuyo objetivo es ser el libro contable de un único token con un tokenomics muy sencillo. Ethereum también es trustless, pero nació con otra ambición: ser una máquina Turing complete para un propósito general, capaz de ejecutar cualquier programa y no solo registrar transferencias.

Y algo muy importante que tiene Ethereum es el concepto de limitación de gas. Cada operación tiene un coste en gas, y cada transacción y cada bloque tienen un límite. Así, un programa no puede ejecutarse sin fin, algo necesario cuando el lenguaje es Turing complete.

Al final, el gas es el mecanismo que permite no solo controlar el gasto, que a veces es algo simbólico, sino también controlar lo que procesamos. Aunque esté limitado, aunque sea informativo, te permite tener una unidad que te diga: esta operación tiene tal coste. Y eso en una red distribuida es importante, porque al final hay que entender que la computación no sale gratis.

Esto sigue siendo válido incluso cuando el gas no cuesta dinero. En redes de consorcio con Besu es habitual configurar el precio del gas a cero, pero el límite se mantiene, porque los recursos de los nodos siguen siendo finitos.

No vamos a hablar de la historia de Ethereum ni de que fue cofundada por Vitalik Buterin. En cualquier web podemos encontrarla y es interesante.

Lo que sí nos interesa es cómo se gobierna hoy. Ethereum no tiene dueño: ninguna empresa ni autoridad central decide su rumbo. La Ethereum Foundation, una entidad sin ánimo de lucro, coordina e impulsa la investigación, pero las decisiones se toman entre muchos actores: los equipos que desarrollan los clientes, empresas, equipos de redes L2, investigadores independientes y universidades.

Es un buen ejemplo de cómo gobernar una red y un protocolo de forma descentralizada, para no depender de un punto único de fallo también en la gobernanza. Es cierto que el poder tiende a concentrarse en una élite técnica, la que tiene el conocimiento para proponer y revisar cambios, pero no se parece a una gran tecnológica como Alphabet, que decide de puertas adentro y patenta sus avances. Aquí todo se hace en abierto, porque Ethereum aspira a ser una infraestructura pública y neutral sobre la que cualquiera pueda construir.

Cualquier persona puede proponer un cambio mediante un [EIP](https://eips.ethereum.org/). La propuesta se debate en abierto, también en las reuniones públicas de los desarrolladores principales (All Core Devs). Si logra consenso, los equipos de clientes la implementan, la prueban en redes de prueba y se activa en la red principal con una actualización (hard fork). Al final, quienes operan los nodos deciden qué software ejecutan aunque en la práctica si quieren ser competitivos se actualizan.

Para entender por qué Ethereum es tan importante, podemos verlo como un gran banco de pruebas a escala global. Al ser una red permissionless, ahí ha pasado de todo y lleva años soportando una enorme carga de estrés. Eso es un lujo, porque cuando usamos Besu, aunque sea en una red privada, detrás tenemos uno de los protocolos mejor probados en batalla que existen.

## Ficha técnica y características

A continuación veremos un resumen de su ficha técnica. No tanto porque vayamos a montar un nodo o a trabajar con él, sino para entender su complejidad y tener un buen ejemplo de todo lo que se puede clasificar cuando hablamos de una red blockchain.

### Ecosistema

Ethereum lo fundaron en 2014 Vitalik Buterin, Gavin Wood, Charles Hoskinson, Anthony Di Iorio y Joseph Lubin, entre otros, y la red principal arrancó en julio de 2015. Su web oficial es [ethereum.org](https://ethereum.org/).

Su propósito es ofrecer una plataforma global y descentralizada para ejecutar smart contracts, una especie de ordenador mundial con estado compartido. Por eso se la considera una blockchain de segunda generación: la primera generación, como Bitcoin, sirve para mover un token, y la segunda añade la posibilidad de programar sobre la propia cadena.

En cuanto a arquitectura, Ethereum no encaja del todo en ninguna categoría. Las redes blockchain se suelen clasificar en monolíticas, que lo hacen todo en una sola cadena (ejecutar transacciones, ordenar bloques y guardar datos), y modulares, que reparten esas funciones entre varias capas.

Ethereum nació monolítica y con los años se fue acercando al modelo modular. Para eso se apoyó en los rollups, redes de capa 2 que ejecutan transacciones fuera de la cadena principal y usan la capa 1 como base de seguridad. Pero nunca ha dejado de ejecutar en su propia capa 1. Hoy apuesta también por escalarla y aspira a convertirse en una capa de liquidación de bajas comisiones y gran volumen. Por eso se entiende mejor como un híbrido que sigue evolucionando.

El consenso es Proof of Stake desde The Merge, en septiembre de 2022. Antes usaba Proof of Work, como Bitcoin, con el algoritmo Ethash. En Proof of Stake no se compite con potencia de cálculo: los validadores bloquean ETH como garantía y pueden perder parte si actúan de forma maliciosa.

Es una red pública y permissionless. Cualquiera puede unirse, ejecutar un nodo, validar o desplegar smart contracts sin pedir permiso a nadie.

En gobernanza hay dos grandes modelos. En la gobernanza on-chain, los cambios del protocolo se votan dentro de la propia cadena, normalmente por quienes tienen el token, y si la votación sale adelante el cambio se aplica de forma automática. Es el modelo de redes como Tezos o Polkadot. En la gobernanza off-chain, las decisiones se toman fuera de la cadena, por consenso social, y después cada operador decide si instala la nueva versión del software.

Ethereum sigue el modelo off-chain para su protocolo, mediante [EIP](https://eips.ethereum.org/), como hemos visto al principio. La gobernanza on-chain sí existe en Ethereum, pero a nivel de aplicación: muchas DAO, como las de Uniswap o ENS, votan sus decisiones con smart contracts sobre la propia red.

La hoja de ruta se organizó durante años en grandes bloques: The Merge (paso a Proof of Stake, ya completado), The Surge (escalabilidad con rollups), The Scourge (resistencia a la censura), The Verge (verificación más sencilla), The Purge (reducir lo que tienen que almacenar los nodos) y The Splurge (mejoras generales). Hoy se resume en objetivos más prácticos, como escalar la capa 1, escalar los blobs para las L2 y mejorar la experiencia de usuario. Las últimas actualizaciones han sido Dencun (2024), que trajo los blobs; Pectra (mayo de 2025), con mejoras en staking y cuentas; y Fusaka (diciembre de 2025), con PeerDAS. La siguiente prevista es Glamsterdam, y después vendrá Hegotá. Puedes seguir su estado en la [hoja de ruta de Ethereum](https://ethereum.org/roadmap/).

### Capacidad y rendimiento

Ethereum usa un modelo de cuentas, a diferencia del modelo UTXO de Bitcoin, y el conjunto de todas sus cuentas forma el estado de la red. Lo explicamos en el apartado de tipos de cuenta.

Es Turing complete, limitado por gas, como vimos al principio.

Se produce un bloque cada 12 segundos, que es la duración de un slot. La finalidad, el momento en que la red da un bloque por definitivo, llega en unos 13 minutos.

El límite de gas por bloque es de unos 60 millones, el doble que en 2024. Lo ajustan los validadores de forma gradual, con cambios pequeños en cada bloque. Como una transferencia simple de ETH consume 21.000 gas, un bloque podría contener unas 2.800 transferencias simples. En la práctica caben muchas menos, porque las operaciones con smart contracts consumen bastante más gas.

Eso deja la capa 1 en unas 25 transacciones por segundo (TPS) de media en uso real. La gran escalabilidad está en las capas 2, que entre todas superan los 200 TPS de media, aunque su capacidad técnica es mucho mayor que su uso actual.

Las L2 publican sus datos en la capa 1 mediante blobs, un tipo de dato barato y temporal pensado para ellas. La red va admitiendo cada vez más blobs sin exigir a los nodos más ancho de banda ni más almacenamiento, porque cada nodo solo descarga y comprueba una parte de los datos en lugar de todos.

La capa 1 apenas se puede personalizar. Quien necesita una red a medida suele montar su propia L2 con frameworks como OP Stack o Arbitrum Orbit, que heredan la seguridad de Ethereum.

De cara al futuro, la hoja de ruta de Ethereum aspira a superar las 100.000 TPS entre la capa 1 y las capas 2. Algunas capas 2, como MegaETH, ya apuntan a transacciones casi en tiempo real, con decenas de miles de TPS en pruebas.

### Resumen tokenomics

Los validadores cobran ETH de nueva emisión y las propinas de los usuarios, como veremos en el modelo de tarifas.

Ethereum carece de suministro máximo (max supply o [hard cap](https://www.cointracker.io/learn/hard-cap)), contando con una oferta total (total supply) y circulante (circulating supply) de unos 121 millones de ETH que fluctúa de forma dinámica —pudiendo ser inflacionaria o deflacionaria— según el equilibrio entre las nuevas recompensas emitidas y las comisiones quemadas por el uso de la red.

En el bloque génesis de 2015 se crearon unos 72 millones de ETH. Unos 60 millones se repartieron en la venta pública (crowdsale) de 2014, con la que se financió el proyecto, y unos 12 millones fueron para la Ethereum Foundation y los primeros colaboradores.

Para ser validador hay que bloquear un mínimo de 32 ETH. Hasta la actualización Pectra, ese era también el máximo, así que los grandes operadores de staking, como pools y exchanges, tenían que mantener miles de validadores de 32 ETH cada uno. Desde Pectra un validador puede acumular hasta 2.048 ETH, lo que les permite agrupar sus saldos en menos validadores y reduce la carga de la red.

El rendimiento del staking ronda el 3 % anual y baja a medida que aumenta el ETH bloqueado.

Ese ETH en staking es lo que protege la red: cuanto más valor hay bloqueado, más caro es atacarla. Por eso existe la emisión, para pagar a quienes aportan esa seguridad.

## La máquina virtual de Ethereum (EVM)

La EVM es el entorno donde se ejecutan los smart contracts de Ethereum. Es el componente de cómputo y el corazón del "ordenador mundial" descentralizado.

La EVM se especificó formalmente en el Yellow Paper, que define el comportamiento de la máquina virtual, sus instrucciones (opcodes) y cómo procesa las transacciones y el estado de la red. Hoy esa especificación se mantiene al día en las especificaciones de ejecución.

### Arquitectura y proceso de compilación

La EVM es una máquina virtual basada en pila (stack-based) que opera con bytecode, un conjunto de instrucciones de bajo nivel. El proceso de ejecución de un smart contract sigue esta cadena:

- Código fuente: los desarrolladores escriben smart contracts en lenguajes de alto nivel como Solidity o Vyper.
- Compilación a bytecode: el código fuente se compila con herramientas como `solc` (el compilador de Solidity), que genera bytecode hexadecimal. Este bytecode es el código máquina que la EVM puede interpretar y ejecutar.
- ABI: junto al bytecode, el compilador genera el ABI (Application Binary Interface), un fichero JSON que describe las funciones del contrato, sus parámetros y lo que devuelven. Las wallets y las aplicaciones lo usan para saber cómo llamar al contrato y cómo interpretar sus respuestas.
- Opcodes: el bytecode está compuesto de opcodes, instrucciones de bajo nivel que representan operaciones individuales (como `ADD`, `MUL`, `SSTORE` o `CALL`). Cada opcode tiene un coste en gas, una unidad que mide el esfuerzo de cómputo y que no es lo mismo que el ETH. Cómo se paga ese gas lo vemos en el apartado del modelo de tarifas. Por ejemplo, `ADD` (sumar dos números) cuesta 3 gas; `SSTORE` (almacenar datos) unos 22.100 gas si escribe un valor nuevo y unos 5.000 si modifica uno existente; y `CREATE` (desplegar un nuevo contrato) 32.000 gas más un coste por cada byte de código.
- Ejecución descentralizada: cuando se invoca un contrato, cada nodo de la red ejecuta el mismo bytecode de forma independiente y determinista, garantizando que todos lleguen al mismo resultado.

Este diseño hace que la EVM sea determinista (siempre produce el mismo resultado para las mismas entradas) y aislada (el código se ejecuta en un entorno seguro sin acceso directo al sistema operativo del nodo).

## Tipos de cuenta

Para entender las cuentas de Ethereum, conviene compararlas con Bitcoin. Bitcoin usa el modelo UTXO (Unspent Transaction Output, salida de transacción no gastada). En él no existen saldos: cada transacción consume salidas de transacciones anteriores y crea salidas nuevas, igual que cuando pagas con un billete de 50 euros y te devuelven el cambio. Tu saldo es la suma de las salidas que puedes gastar, y lo calcula tu wallet. Los nodos solo tienen que mantener el conjunto de salidas sin gastar, lo que hace la validación sencilla, pero complica mucho programar lógica que necesite recordar información entre transacciones.

Ethereum usa en cambio un modelo de cuentas, más parecido a un banco: cada dirección tiene su saldo y cada transacción lo actualiza directamente.

Cada cuenta lleva también un contador de las transacciones que ha enviado, llamado nonce. La primera transacción lleva el número 0, la siguiente el 1, y así sucesivamente. Gracias a ese número, la red procesa las transacciones en orden y no acepta dos veces la misma.

El protocolo define dos tipos de cuenta, y un tercero que nace de combinarlos.

Las EOA (Externally Owned Account, cuenta de propiedad externa) son las cuentas de los usuarios. Nacen de un par de claves: la dirección se obtiene con un hash de la clave pública, que a su vez se deriva de la clave privada. Quien tiene la clave privada controla la cuenta, firma sus transacciones y paga su gas. La wallet solo guarda esas claves y firma; los activos siempre están en la blockchain.

Las CA (Contract Account, cuenta de contrato) son los smart contracts. No tienen clave privada, así que no pueden firmar ni iniciar nada por sí mismas: guardan su código y sus datos y solo se ejecutan cuando las llama una EOA o cuando las llama otro contrato. Como patrón de diseño, es habitual que un contrato tenga un owner, normalmente la EOA que lo desplegó, con los permisos que le dé el propio código del contrato. El owner puede renunciar a esos permisos, y desde ese momento el contrato queda sin dueño y nadie puede cambiar sus reglas.

Las smart accounts unen las dos ideas: son cuentas de usuario que funcionan como un contrato, con sus propias reglas de validación. Esto se conoce como [abstracción de cuentas](https://ethereum.org/roadmap/account-abstraction/) y permite, por ejemplo, exigir varias firmas, recuperar el acceso mediante personas de confianza o que un tercero pague el gas. Se puede hacer con el estándar [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337) y, desde Pectra, con [EIP-7702](https://eips.ethereum.org/EIPS/eip-7702), que permite a una EOA delegar en el código de un contrato sin cambiar de dirección.

Otra forma de combinar las dos ideas son las token bound accounts del estándar [ERC-6551](https://eips.ethereum.org/EIPS/eip-6551). Aquí la cuenta de contrato no pertenece a una persona, sino a un NFT, y la controla quien posea ese NFT. Así el NFT puede tener sus propios activos, como ETH, tokens u otros NFT. Por ejemplo, en un videojuego un personaje en forma de NFT puede llevar consigo su inventario, y si se vende el personaje, el inventario va con él.

En cada momento, Ethereum tiene una foto de todas sus cuentas: cuánto saldo tiene cada una, su nonce y, en el caso de los contratos, su código y los datos que guardan. Por ejemplo, el contrato de un token guarda la lista de direcciones que tienen ese token y el saldo de cada una. A esa foto se le llama el estado de Ethereum. Cada bloque nuevo la cambia, porque sus transacciones mueven saldos y modifican datos.

El estado no va dentro de los bloques. Cada nodo lo guarda en su propia base de datos, organizado en una estructura llamada Merkle Patricia Trie. Los bloques solo incluyen un hash del estado completo, la state root. Si un nodo calcula ese hash con su copia y coincide con el del bloque, sabe que su copia es correcta.

El problema es que el estado no deja de crecer, porque cada cuenta o contrato nuevo se queda en él, y cada nodo tiene que almacenarlo entero. La hoja de ruta de Ethereum busca que los nodos puedan validar bloques sin guardar todo el estado.

## Smart contracts

Este apartado resume lo esencial de los smart contracts en Ethereum. Para entenderlos en profundidad, consulta el documento de [smart contracts](smart-contracts.md).

Un smart contract es un programa que vive en la blockchain y en el que se codifican las condiciones que debe cumplir un acuerdo entre partes. Todos los nodos lo ejecutan igual, así que el resultado es transparente, verificable y no depende de nadie en concreto.

Los datos de un contrato, como los saldos de un token, forman parte del estado de Ethereum. Cuando una transacción llama a un contrato, cada nodo la ejecuta en la EVM y modifica esos datos en su copia local del estado. El estado no viaja en el bloque, pero sí su huella: tras ejecutar todas las transacciones, el proponente calcula la nueva state root y la pone en la cabecera del bloque, y el resto de nodos comprueban que obtienen la misma al ejecutarlas. Lo vemos paso a paso en [producción de bloques y finalidad](#producción-de-bloques-y-finalidad).

Es el programa que:

- Recibe transacciones iniciadas por cuentas externas (EOA)
- Valida condiciones según la lógica programada
- Ejecuta las consecuencias definidas o revierte la operación si no se cumplen
- Puede invocar otros contratos dentro de la misma transacción, pero el origen siempre es una EOA

Características clave:

- No se autoejecutan: necesitan ser iniciados por una transacción externa
- Ejecución determinista: siempre producen el mismo resultado para las mismas entradas
- Inmutables: una vez desplegados, su código no puede modificarse
- Transparentes y verificables: el código y el estado son públicos
- Auditables: el historial de transacciones es inmutable
- Resilientes: no tienen un punto único de fallo

Aunque los contratos son inmutables por diseño, en la práctica existen patrones para permitir su actualización. El más común es el proxy pattern, donde un contrato (el proxy) guarda los datos y delega las llamadas a otro contrato que contiene la lógica. Esto permite cambiar el contrato de lógica en el futuro sin perder el estado ni la dirección del contrato original.

### Estándares ERC y composabilidad

Para que contratos de autores distintos puedan entenderse, Ethereum define estándares llamados ERC (Ethereum Request for Comments). Son una categoría de [EIP](https://eips.ethereum.org/EIPS/eip-1) dedicada a estándares de aplicación: no cambian el protocolo, sino que fijan qué funciones y eventos debe tener un contrato para un uso concreto, como una plantilla. Los ejemplos más conocidos son ERC-20 para tokens fungibles, ERC-721 para NFT y ERC-1155 para gestionar varios tipos de token en un mismo contrato.

Los ERC se publican y debaten en [ercs.ethereum.org](https://ercs.ethereum.org/), donde se puede consultar cada estándar, su estado y su especificación. Es la referencia oficial para saber cómo debe comportarse un contrato que dice cumplir un estándar.

Gracias a estos estándares aparece una de las características más importantes de Ethereum: la composabilidad. Como los contratos son públicos y siguen interfaces comunes, cualquier contrato, wallet o aplicación puede usar otro sin pedir permiso, como si fueran piezas de lego. Por ejemplo, un token ERC-20 recién creado funciona desde el primer día en cualquier wallet o exchange descentralizado sin que nadie tenga que adaptarlos. Es lo que ha permitido que el ecosistema crezca tan rápido, sobre todo en DeFi.

Para ver cómo se implementan estos estándares en la práctica, la referencia es [OpenZeppelin](https://docs.openzeppelin.com/contracts/), una biblioteca de smart contracts auditados y muy usados que sirve como base para diseñar contratos seguros.

## El modelo de tarifas (gas)

Toda operación en Ethereum (desde una transferencia hasta la ejecución de un contrato complejo) tiene un coste computacional medido en gas. El gas es una unidad abstracta que representa el esfuerzo de cálculo, y su precio se paga en gwei (una fracción de ETH).

El coste total de una transacción se calcula con la siguiente fórmula:

`Coste total = gas usado * (tarifa base + propina)`

El modelo de tarifas, introducido con EIP-1559, se descompone en los siguientes elementos:

- Tarifa base (base fee): es el precio mínimo por unidad de gas que una transacción debe pagar para ser incluida en un bloque. El protocolo la ajusta automáticamente según la congestión de la red. Esta tarifa se quema por completo, lo que significa que se retira permanentemente de la circulación, y es la base del posible efecto deflacionario de Ethereum.
- Propina (priority fee o tip): es un pago adicional y voluntario que el usuario ofrece al validador para incentivar que su transacción se procese con mayor rapidez. Esta propina constituye un ingreso directo para el validador.

A diferencia de Bitcoin, en Ethereum no hay un premio fijo para quien produce cada bloque. El ETH de nueva emisión se reparte en cada epoch entre todos los validadores activos, en proporción a lo que tienen en staking, como pago por sus votos. Cuanto más ETH hay en staking, más ETH nuevo se reparte en total, pero crece más despacio que el ETH bloqueado. Por ejemplo, si el ETH en staking se multiplica por cuatro, la emisión solo se multiplica por dos, así que cada validador gana la mitad en proporción a lo que tiene bloqueado. Es una regla intencionada del protocolo: cuando hay poco ETH en staking, la rentabilidad alta anima a sumarse como validador y refuerza la seguridad de la red, y cuando hay mucho, evita que la emisión se dispare y genere demasiada inflación.

Además, el validador que propone un bloque cobra las propinas de sus transacciones y el MEV (Maximal Extractable Value), que es el valor que se puede obtener al reordenar, incluir o excluir transacciones dentro de un bloque.

A continuación, se detallan los conceptos técnicos clave del sistema de gas:

- gasUsed: la cantidad total de gas que una transacción ha consumido.
- gasLimit: el máximo de gas que un usuario está dispuesto a gastar en una transacción. Sirve como mecanismo de seguridad para evitar que errores en un contrato consuman todos los fondos de una cuenta.
- baseFee: la tarifa base calculada por el protocolo, que se quema.
- maxPriorityFeePerGas: la propina máxima por unidad de gas que se paga al validador.
- maxFeePerGas: el precio máximo total por unidad de gas (tarifa base más propina) que el usuario está dispuesto a pagar.
- gasPrice: un concepto del modelo de tarifas antiguo (legacy) que ha sido mayormente reemplazado por `maxFeePerGas` y `maxPriorityFeePerGas` tras EIP-1559.

## Producción de bloques y finalidad

Todo empieza en la mempool, la sala de espera donde los nodos guardan las transacciones firmadas que todavía no están en ningún bloque. Las transacciones llegan de forma continua, pero la red no las procesa una a una: las agrupa en bloques siguiendo un reloj común, que avanza en fracciones de 12 segundos llamadas slots.

En cada slot, el protocolo elige al azar un validador para proponer el bloque. Es un validador como los demás, pero en ese slot es el único que propone. Toma transacciones de la mempool, sobre todo las que ofrecen más propina, y las mete en el bloque hasta llenar el límite de gas, unos 60 millones. Ese límite es lo que fija la capacidad de la red: no hay un número fijo de transacciones por bloque, sino un presupuesto de gas, y cada transacción gasta una parte según lo que haga. Las que no caben esperan al siguiente slot.

El proponente ejecuta las transacciones, calcula la nueva state root, la pone en la cabecera del bloque y difunde el bloque completo a la red.

El resto de nodos reciben el bloque, vuelven a ejecutar sus transacciones y comprueban que obtienen la misma state root. Además, un grupo de validadores asignados a ese slot, llamado comité, vota que el bloque es correcto. Ese voto firmado se llama atestación (attestation). Los comités se forman al inicio de cada epoch, que agrupa 32 slots, unos 6,4 minutos: el protocolo reparte al azar a todos los validadores activos entre los 32 slots, así que cada validador vota una vez por epoch.

En la práctica, la mayoría de proponentes no construyen el bloque ellos mismos. Usan un programa aparte, MEV-Boost, que les ofrece bloques ya construidos por constructores especializados y les paga más por usarlos, porque esos bloques ordenan las transacciones para obtener ganancias extra ([MEV](https://ethereum.org/developers/docs/mev/)).

Con esas atestaciones el bloque se consolida en la cadena, pero todavía podría revertirse en casos excepcionales. Pasa a ser definitivo, lo que se llama finalidad (finality), cuando validadores que suman 2/3 del ETH en staking lo apoyan durante dos epochs seguidos, unos 13 minutos.

Revertir un bloque finalizado obligaría a muchos validadores a votar dos veces, algo que el protocolo castiga destruyendo parte de su stake (slashing). Un ataque así costaría al menos 1/3 de todo el ETH en staking.

Si más de 1/3 del ETH en staking deja de votar, la red no llega a los 2/3 y deja de finalizar bloques, aunque los sigue produciendo. Para salir de esa situación se activa el inactivity leak: los validadores inactivos pierden su stake poco a poco hasta que los activos vuelven a sumar 2/3 y la red recupera la finalidad. Puedes ampliar la información en la documentación oficial sobre [Gasper](https://ethereum.org/developers/docs/consensus-mechanisms/pos/gasper/) y sobre [recompensas y penalizaciones](https://ethereum.org/developers/docs/consensus-mechanisms/pos/rewards-and-penalties/).

## Las capas de un nodo: ejecución, consenso y validación

Desde The Merge, un nodo de Ethereum no es un único programa, sino varios que se reparten el trabajo y se comunican entre ellos en el mismo ordenador:

- Cliente de ejecución (capa de ejecución): recibe y difunde las transacciones, mantiene la mempool y el estado, y ejecuta los bloques en la EVM. Es el que calcula la state root resultante, junto con las raíces de las transacciones y de los recibos. Ejemplos son Geth, Besu, Nethermind, Erigon o Reth.
- Cliente de consenso (capa de consenso o Beacon Chain): aplica las reglas de Proof of Stake, es decir, quién propone cada bloque, quién vota, cuál es la cadena canónica y qué bloques están finalizados, y difunde bloques y atestaciones por su propia red P2P. Ejemplos son Prysm, Lighthouse, Teku, Nimbus o Lodestar.
- Cliente de validación (validator client): guarda las claves de uno o varios validadores y firma en su nombre los bloques que les toca proponer y las atestaciones que les toca emitir. No es una capa del protocolo, sino un rol que se apoya en el cliente de consenso. Lo distribuyen los mismos equipos que el cliente de consenso, unas veces como programa aparte y otras integrado en él.

El cliente de ejecución y el de consenso se comunican mediante la Engine API, protegida con un secreto compartido (JWT). Un nodo completo necesita los dos, mientras que el cliente de validación solo lo necesita quien participa en el consenso con ETH en staking. Es decir, se puede ejecutar un nodo completo sin ser validador.

El reparto de tareas en cada slot no lo decide ningún nodo, lo fija el propio protocolo. A partir del estado de la Beacon Chain y de un valor aleatorio que los validadores generan entre todos (RANDAO), cualquier cliente de consenso calcula de forma determinista qué validador propone en cada slot de un epoch y qué validadores forman cada comité. Así, cada cliente de validación sabe de antemano cuándo le toca actuar.

Cuando a un validador le toca proponer, los tres clientes colaboran así:

- El cliente de validación pide el bloque al cliente de consenso, y este se lo pide por la Engine API al cliente de ejecución.
- El cliente de ejecución toma transacciones de la mempool, las ejecuta en la EVM y calcula la nueva state root, que queda en la cabecera del bloque de ejecución (execution payload). Si el validador usa MEV-Boost, ese bloque de ejecución lo construye un constructor externo.
- El cliente de consenso envuelve el bloque de ejecución en un bloque de la Beacon Chain, el cliente de validación lo firma y el cliente de consenso lo difunde a la red.

En el resto de nodos, el cliente de consenso recibe el bloque y entrega el bloque de ejecución a su cliente de ejecución, que vuelve a ejecutar las transacciones y comprueba que obtiene la misma state root. Si todo es correcto, los validadores del comité de ese slot firman con su cliente de validación una atestación que vota por ese bloque.

Es el mismo proceso que hemos visto en [producción de bloques y finalidad](#producción-de-bloques-y-finalidad), pero visto desde el software de cada nodo.

## Tipos de nodo

No todos los nodos guardan lo mismo. Según cuánta historia conservan y si ejecutan o no las transacciones, se distinguen tres tipos:

- Nodo completo (full node): ejecuta todas las transacciones, verifica cada bloque y mantiene el estado actual de todas las cuentas. Para no crecer sin límite, elimina los estados antiguos (pruning) y solo conserva los de los últimos bloques. Geth guarda los de los últimos 128 bloques, unos 26 minutos, y Besu con su almacenamiento Bonsai, 512 bloques por defecto, unos 102 minutos.
- Nodo de archivo (archive node): es un nodo completo que además conserva todos los estados históricos, desde el bloque génesis. Ocupa mucho más espacio y lo usan sobre todo exploradores de bloques, como Etherscan, y servicios de análisis.
- Nodo ligero (light node): no ejecuta transacciones ni guarda los bloques ni el estado. Solo sigue las cabeceras de los bloques, que incluyen la state root, y cuando necesita un dato, como el saldo de una cuenta, se lo pide a un nodo completo junto con una prueba de Merkle que comprueba contra esa state root. Así puede funcionar en un móvil o en una wallet sin confiar a ciegas en el nodo que le responde.

La diferencia entre un nodo completo y uno de archivo se nota al consultar la red. Mediante JSON-RPC se puede pedir el estado de una cuenta en un bloque concreto, por ejemplo su saldo de hace un año con `eth_getBalance` indicando el número de bloque. Un nodo completo solo puede responder para los bloques recientes cuyo estado conserva; para cualquier bloque anterior hace falta un nodo de archivo.

## Ejemplo: el recorrido de una transacción

Para ver cómo encajan las piezas de este documento, sigamos una transacción desde que se envía hasta que queda finalizada. Por ejemplo, Ana paga 10 USDC a Luis desde su wallet.

Ana firma la transacción en su wallet con la clave privada de su EOA. La transacción incluye su nonce, el gas máximo que está dispuesta a gastar (gasLimit) y lo que está dispuesta a pagar por cada unidad de gas, propina incluida (maxFeePerGas y maxPriorityFeePerGas).

La wallet la envía a un nodo, que comprueba que la firma es válida, que el nonce es el siguiente y que Ana tiene saldo para pagar el gas. Después la reenvía a otros nodos y así entra en la mempool, la sala de espera de las transacciones pendientes. Las transacciones llegan de forma continua, cada una cuando su usuario la envía, y en los 12 segundos de un slot se acumulan cientos.

Cuando empieza el slot, el validador elegido para proponer el bloque toma las transacciones que hay en ese momento en la mempool y, sobre todo por propina, va metiendo las que caben hasta llenar el límite de gas del bloque. En la práctica, casi siempre delega esta tarea en un constructor de bloques especializado mediante MEV-Boost. Las que no entran siguen esperando al siguiente bloque.

El cliente de ejecución del proponente ejecuta las transacciones del bloque en la EVM. En el caso de Ana, ejecuta la función de transferencia del contrato de USDC, que resta 10 al saldo de Ana y suma 10 al de Luis en los datos del contrato. Se cobra el gas usado: la tarifa base se quema y la propina va al proponente. El estado cambia y el proponente pone la nueva state root en la cabecera del bloque.

El cliente de consenso del proponente difunde el bloque completo a la red. Los demás nodos vuelven a ejecutar sus transacciones y comprueban que obtienen la misma state root, y los validadores del comité de ese slot votan por él con sus atestaciones.

En este punto la transacción ya aparece en un bloque, pero todavía podría revertirse. Cuando validadores que suman 2/3 del ETH en staking lo han apoyado durante dos epochs seguidos, unos 13 minutos, el bloque queda finalizado y el pago de Ana es definitivo.

```mermaid
flowchart TD
    A[Ana firma la transacción en su wallet] --> B[Un nodo la comprueba y la reenvía]
    B --> C[Espera en la mempool]
    C --> D[Empieza un slot y el proponente elige transacciones hasta llenar el límite de gas]
    D --> E[La EVM ejecuta el bloque y cambia el estado]
    E --> F[Los demás nodos lo vuelven a ejecutar y el comité lo atestigua]
    F --> G[Tras dos epochs, unos 13 minutos, queda finalizado]
```

[//todo: crear con IA una representación animada del recorrido de la transacción que sustituya o complemente este diagrama]

## Inflación y ultrasound money

A diferencia de Bitcoin, Ether (ETH) no tiene un suministro máximo fijo. Su política monetaria ha evolucionado para priorizar la seguridad de la red y la sostenibilidad económica. Con la introducción de EIP-1559 en 2021 y la transición a Proof of Stake en 2022, el modelo cambió radicalmente:

- Emisión de ETH: se crea nuevo ETH como recompensa para los validadores que aseguran la red. Esta emisión es mucho menor que en la era PoW.
- Quema de tarifas: una parte de las comisiones de cada transacción, la tarifa base (base fee), se destruye permanentemente (se "quema").

Cuando hay mucha actividad en la red, se puede quemar más ETH del que se emite, y entonces el suministro baja. Esto pasó entre 2022 y 2023 y dio lugar a la idea de ultrasound money: un activo que, a diferencia del sound money (como el oro o Bitcoin), no solo es escaso, sino que su suministro se reduce con el uso.

Hoy esa idea no se cumple. Desde 2024 la mayor parte de la actividad se ha ido a las L2, que pagan muy poco a la capa 1. Se quema mucho menos ETH y el suministro vuelve a crecer, aunque menos de un 1 % al año. Puedes seguir la emisión y la quema en tiempo real en [ultrasound.money](https://ultrasound.money/).

El futuro está abierto. Ethereum está ajustando lo que pagan las L2 y quiere escalar también la capa 1, pero que ETH vuelva a ser deflacionario dependerá de cuánta actividad haya en la red.

Todo esto muestra lo delicado que es el equilibrio económico de una red pública: la emisión, la quema y las comisiones tienen que estar bien ajustadas para que validadores y usuarios sigan participando y la red se mantenga segura sin un dueño. En una red privada basada en Besu, como las de la administración, esta complejidad desaparece en gran parte, porque los nodos los operan entidades conocidas y no hace falta un token que incentive su participación.

## Herramientas y ecosistema

Para interactuar con este ecosistema, los usuarios necesitan herramientas básicas:

- Etherscan: un explorador de bloques centralizado que usa nodos completos (full nodes) y nodos de archivo (archive nodes) para mostrar todas las transacciones, saldos y códigos de contratos de forma transparente. Cualquiera puede ejecutar su propio nodo completo descargando software como Geth o Besu y sincronizándose con la red.
- Ethernodes.org: un servicio de monitorización que proporciona estadísticas en tiempo real sobre los nodos de ejecución de Ethereum. Muestra métricas clave como la distribución geográfica de los nodos, la diversidad de clientes (fundamental para la resiliencia de la red), el historial de sincronización y las tendencias de descentralización.
- Wallets: guardan las claves y firman transacciones. MetaMask es la más conocida, y Rabby o Rainbow son alternativas habituales. ethereum.org mantiene un [buscador de wallets](https://ethereum.org/wallets/find-wallet/) para elegir según tus necesidades.
- ENS (Ethereum Name Service): sistema que permite usar nombres legibles (por ejemplo, nombre.eth) en lugar de direcciones hexadecimales largas.
- Redes de prueba (testnets): redes como Sepolia o Hoodi que simulan el entorno de Ethereum pero usan ETH sin valor real. Son fundamentales para que desarrolladores y usuarios prueben aplicaciones sin riesgo económico antes de usarlas en la red principal (mainnet).

## Qué se aplica a una red basada en Besu

Una red privada basada en Besu comparte con Ethereum todo lo que tiene que ver con la ejecución: la EVM, los tipos de cuenta, los smart contracts, los estándares ERC y el gas como medida de cómputo. Por eso un contrato o una herramienta de Ethereum suele funcionar en ella sin cambios.

Lo que no se aplica es la parte económica y de consenso público: no hay staking, slashing ni ultrasound money. Con QBFT, los nodos los operan entidades conocidas y cada bloque es definitivo en cuanto se produce, sin esperar unos minutos como en Ethereum.

---
