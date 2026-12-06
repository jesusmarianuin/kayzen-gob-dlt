# Resumen de conceptos criptoeconómicos de Token Engineering Community

Este documento recoge los conceptos de tokens, economía, cryptoeconomía y gobernanza presentes en el material del repositorio: los documentos de la web de la comunidad (Academy, Library, Getting Started, Services) y el MVP Workshop (README, Token Modeling Canvas, notebook de simulación cadCAD, smart contracts y diagrama de flujos). Quedan fuera el calendario de eventos, el contexto histórico, los textos legales y la mecánica interna del código.

## Token engineering y cryptoeconomía

Token engineering es un campo transdisciplinar que toma prácticas de systems, electrical, robotics y controls engineering, y también de Behavioural y Ecological Economics, Operations Research, AI y optimization. Es una metodología que va de la ideación al diseño, modeling, simulación, testing, despliegue y mantenimiento.

Su objetivo declarado es construir cryptoeconomic systems que funcionen y sigan funcionando, robustos frente a exploits, consecuencias no deseadas y cascade failures, para proteger y empoderar a los usuarios. Se compara con infraestructura pública como puentes y redes eléctricas: los sistemas económicos futuros también requieren un diseño riguroso para ser fiables en condiciones muy variables.

En el corpus se usan "cryptoeconomic" y "tokeneconomic" como sinónimos, de forma indistinta, y se remite como referencia al paper Foundations of Cryptoeconomic Systems, de Shermin Voshmgir y Michael Zargham. La disciplina declara explícitamente que token engineering "no es solo sobre tokens": abarca el diseño del sistema completo, no únicamente el token. También se menciona la formalización matemática de mecanismos del Institute for Cryptoeconomics de la Vienna University of Economics & Business, con referencia a la investigación de Michael Zargham.

## Proceso de ingeniería de un sistema tokenizado

El diseño es inverso: se parte de los goals deseados del sistema y se trabaja hacia atrás para determinar las propiedades y la estructura necesarias, mediante una baseline assessment con system mapping y canvassing.

El siguiente paso son los stock & flow diagrams, una especie de "circuito" del sistema que rastrea flujos de tokens que pueden representar funds, governance, reputation y más. Los assets y capacidades valiosos de los miembros son stocks, las interacciones y relaciones definen flows, y el comportamiento de los usuarios, sus acciones y las políticas del sistema definen la dinámica de esos flows. Los sistemas tokenizados se describen como complejos y no lineales.

Los mecanismos se diseñan de forma que ciertas propiedades se cumplan bajo todas las condiciones, mediante formalización matemática. Para facilitarlo, Commons Stack trabaja en un toolkit de mecanismos y design patterns personalizables y reutilizables, y el token engineer continúa el proceso aplicando Cryptoeconomic Patterns ya existentes, adaptándolos o creando mecanismos nuevos.

Con los estados, mecanismos y comportamientos claros, se elabora la differential specification: la representación de los flows con system policies, agent behaviours y procesos exógenos (eventos externos aleatorios), junto con sus patrones de interacción. Es el paso previo al wiring de la simulación, que se hace con cadCAD antes del despliegue en producción e incluye A/B testing, parameter sweeps y Monte Carlo analyses.

Por último llega el testing IRL: implementar y hacer dogfooding del sistema en entornos controlados y de bajo riesgo, e iterar el modelo con lo aprendido en el despliegue. La ingeniería no promete resultados perfectos, pero sí modelos replicables y mejorables.

Como representación formal del sistema se usan los Generalized Dynamical Systems (state representation, actions, policies y behaviors) y la Parameter Selection under Uncertainty. Las notas del corpus resumen el proceso completo en esta secuencia: initial vision, stakeholder map, system design, selecting component, simulations, behavioral data y attack vectors, security y living digital twin.

## El ecosistema criptoeconómico

Las Web3 economies se definen como ecosistemas que permiten la interacción directa de múltiples stakeholders. Estas interacciones están acotadas por un action space definido e impulsadas por incentivos económicos y no económicos. El design space cubre contribuciones de oferta y demanda, curation, verification, governance y toma de decisiones, y ownership compartida y distribuida.

El curso Ecosystem Value Flows empieza donde terminan los canvas de Business Model Generation y baja hasta los stocks y flows del sistema, prerrequisito para definir mecanismos económicos y para validar y stress testear el modelo. Los canvas se adaptan para centrarse en value flows y motivaciones como inputs del diseño de incentive mechanisms.

El MVP aplica este enfoque con un Token Modeling Canvas del proyecto Connect2Evolve (Diffusion Hackathon 2019), organizado en nueve bloques: problem/needs, proposed solution, token use-case, participant incentivisation, user/customer segments, desired token velocity, interaction channels, revenue streams / token value growth y cost structure. Token velocity figura así como uno de los conceptos a definir para el sistema. Como partes incentivadas, el canvas enumera households, business users, priority users (hospitals), operators, contractors, local government y community (donators).

En el TEGG 2019 se afirma que "cryptoeconomic systems will redefine the way we understand business and economics in the 21st century", y se reconoce la dificultad de crear tokenized ecosystems.

## Modelo de token aplicado: el caso Solarcontainer

El modelo explica los flujos de valor que se crean a través del consumo de energía: información, energía y dinero. El activo aparece como Solarcontainer en el README, solar container en el canvas y Solartainer en el diagrama, la simulación y el contrato.

La entrada de capital llega por donaciones. Donar en una STO cualifica al donante para recibir Impact Tokens según la proporción entre su donación y la suma de todas las donaciones, que equivale al precio del Solarcontainer. El diagrama lo expresa como tokenAllocation = donation / priceOfSolartainer.

Los Impact Tokens se definen como "proof of kwh". Se mintan según los kWh consumidos, a una tasa de w Impact Tokens por kWh, y se reparten un 50% a los consumidores y un 50% a los donantes, estos últimos en proporción a su donación.

Los usuarios prepagan la electricidad en FIAT o crypto; el pago se convierte a DAI, una stablecoin, y se guarda como Deposited Funds. El consumo se mide en un Smart Meter, que envía los datos al sistema. Los ingresos van a un Revenue Pool que se reparte entre el Grant Pool y el Contractor y el Operator. El diagrama define el pago al Operator como FEE = constantFee + constantFee × (currentProduction / maxProduction).

El precio por kWh se formula de forma distinta según el documento. El canvas y el README dicen que depende de demand/supply. El diagrama lo define como kwhPrice = startingPrice × batteryLevel / maxBatteryLevel, de modo que sube cuando la batería está llena. La simulación lo calcula como 0.07 × (1 + (12.5 − nivel de batería) / límite de batería), con un tope en el precio máximo, de modo que sube cuando la batería se vacía; el valor 12.5 es la mitad de la capacidad de la batería, 25 kWh. La simulación declara también un precio mínimo, min_price, como condición inicial, aunque la actualización del precio solo aplica el máximo. El contrato, por su parte, calcula un precio que crece de forma lineal con los kWh acumulados y no baja.

Los Impact Tokens otorgan Voting Power sobre el Grant (DAI). El canvas dice que los stakeholders gobiernan cómo se reparte el resto del dinero, y el README afirma que los inversores pueden participar en un voting system. Esta votación forma parte del diseño, pero ni los contratos ni la simulación la implementan.

El problema declarado incluye también la fractional ownership: transferir la propiedad fraccionada del contenedor y la propiedad y el uso del dinero recaudado.

La simulación en cadCAD modela agentes por tiers (priority, business, leisure), cada uno con su propio energy appetite, además de una producción que decae con el tiempo, mantenimiento cada 150 días, capacidad de batería, precio horario y costes de operación. El canvas promete priorizar la distribución de energía a los hospitals; en la simulación, esa prioridad consiste en que el tier priority consume primero y su demanda no depende del precio, mientras que la demanda de business y leisure se modula de forma inversa con el cociente entre el precio actual y el precio máximo. Sus state variables son ownership, energy_prod, energy_appetite, energy_cons, energy_revenue, maintenance_cost, op_cost, bat_level, price_per_kwh y production_efficiency. La ownership se mantiene constante durante toda la simulación, y el código deja marcado como TODO modelar su dinámica. El README afirma que la simulación confirmó que el modelo "should work as desired", aunque la simulación solo modela flujos de energía, ingresos y costes: no incluye Impact Tokens, donaciones, Grant ni votación.

En los smart contracts, el contrato Solartainer gestiona los tokens autorizados para el prepago y los saldos prepagados de cada cuenta. Registra (mint) los kWh producidos hasta un máximo y, al consumirlos (burn), descuenta su importe del saldo y acuña Impact Tokens para el consumidor. La conversión del pago se hace con un ratio fijo de 1, con un comentario que indica que el rate debe ser variable y obtenerse de un oracle. El contrato ImpactToken es un ERC20 que expone mint y burn sin control de acceso.

## Gobernanza, votación y sistemas de recompensa

Computational Social Choice (COMSOC) se ocupa del diseño y análisis de principios algorithmic y game-theoretic para tomar decisiones comunitarias que respeten las preferencias de los miembros. Abarca tareas como dividir recursos entre agentes, asignar agentes a recursos (matching) y tomar decisiones aceptables y beneficiosas para la comunidad. En crypto se aplica tanto a nivel de red, en la selección de un validator committee y en el voting-based consensus, como en operaciones de governance, por ejemplo cambiar un protocolo o decidir el uso del DAO treasury. Los subtemas que se tratan son preference aggregation, voting systems y the governance scalability problem.

Conviction voting aparece como mecanismo de votación implementado por 1Hive; la biblioteca enlaza un notebook de BlockScience sobre el mecanismo y los chats de 1Hive donde se discute su implementación.

Los reward systems son un elemento clave para los DAOs: sirven para hacer crecer el valor del ecosistema, recompensar a los contributors y otorgar poder de decisión (governance tokens) a quienes aportan valor al DAO. La agenda del DAO Rewards Systems Assemblage recorre cómo definir el success y medir el value add, el challenge de los rewards systems, la community evolution, la intrinsic y extrinsic motivation, el information overload, los ownership rewards, la power distribution y las equal opportunities, y la relación entre DAOs y UBI.

El curriculum de TE Fundamentals incluye Crypto-economic Systems, The Engineering Design Process, Game Theory, Mathematics, Systems Theory, Simulations, Scientific Computing, y Computer-aided, Token-based Governance. TE360, por su parte, plantea como temas de discusión el poder de los incentivos, la construcción de sistemas económicos, decentralization y permissionless systems, governance as capital y Engineering Ethics.

## Conceptos económicos mencionados sin desarrollo

El corpus nombra varios conceptos en títulos de eventos y listas de recursos, sin definirlos ni explicarlos, y remite a enlaces externos para su desarrollo: stablecoins, Token Bonding Curves, Quadratic Funding, Local Currency, UBI, Elinor Ostrom, RAI, Balancer, SourceCred, Commons Stack, AMM y shared liquidity, composability, economic attacks, convergence, cryptoeconomic audits, network formation games, ergodicity economics, social impact bonds, game theory, system dynamics, population games y evolutionary dynamics, computational social choice y algorithmic game theory.

## Herramientas del modelado token-económico

cadCAD es un paquete open source en Python para diseñar, testear y validar sistemas complejos mediante simulación, y la comunidad lo presenta como la base del open token engineering. tokenSPICE se cita junto a cadCAD como herramienta de modelado.

Machinations es una plataforma para diseñar, predecir y optimizar game economies de juegos premium, free-to-play y play-to-earn, que nació como investigación de PhD en la University of Amsterdam.

Balancer y HydraDX aparecen como casos de simulación de AMMs y de compartición de liquidez. HydraDX se describe como un protocolo cross-chain que gestiona todos los activos en un único shared liquidity pool.
