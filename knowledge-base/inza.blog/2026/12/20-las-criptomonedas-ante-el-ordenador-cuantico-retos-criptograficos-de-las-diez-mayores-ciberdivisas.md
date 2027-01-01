# Las criptomonedas ante el ordenador cuántico y la IA criptoanalista: retos criptográficos de las diez mayores criptodivisas

Post: <https://inza.blog/2026/12/20/las-criptomonedas-ante-el-ordenador-cuantico-retos-criptograficos-de-las-diez-mayores-ciberdivisas/>

Fecha: 2026-12-20

El post repasa cómo usan la criptografía las diez mayores criptomonedas y cuánto las expone un ordenador cuántico. El contexto es el [aviso de la NSA](https://inza.blog/2026/12/03/de-la-criptografia-poscuantica-a-la-posia-la-alerta-de-la-nsa-y-de-las-grandes-tecnologicas/) del 2 de diciembre de 2026 y la [recomendación de Mozilla y Let's Encrypt](https://www.tigertrust.io/blog/p-256-rsa-2048-key-size-guidance) de abandonar P-256 y RSA de 2048 bits. A diferencia de un certificado web, cambiar la firma de una cadena de bloques exige que la comunidad acepte un cambio de protocolo y que cada tenedor mueva sus fondos.

Las funciones hash que encadenan los bloques, los árboles de Merkle y la minería resisten bien. El punto débil es la firma de las transacciones, basada en curvas elípticas: con el algoritmo de Shor se podría obtener la clave privada a partir de la pública. En las redes de prueba de participación también tendrá que migrar la firma de los validadores.

El riesgo depende de cuándo queda a la vista la clave pública:

- Bitcoin: expuesta en direcciones reutilizadas, P2PK y Taproot. Serían entre 6 y 6,9 millones de BTC, alrededor de un tercio del total ([datos de Glassnode](https://cryptobriefing.com/glassnode-bitcoin-quantum-exposed-supply)).
- Ethereum, BNB, Tron, Hyperliquid y XRP: expuesta desde la primera transacción de la cuenta.
- Solana: expuesta siempre, porque la dirección es la propia clave.
- Tether y USDC: dependen de la red en la que circulan, aunque sus emisores pueden congelar y reemitir saldos.

Ninguna de las diez protege todavía a todos sus tenedores con firmas poscuánticas. Estado de los proyectos:

- [Zcash](https://www.crypto-reporter.com/news/zcash-activates-nu8-mainnet-upgrade-with-post-quantum-transparent-addresses-134539/): desde el 17 de diciembre ofrece direcciones transparentes con firmas basadas en hashes.
- [Ethereum](https://pq.ethereum.org): su [hoja de ruta](https://ethereum.org/roadmap/security/) apunta a diciembre de 2029.
- Bitcoin: la [BIP-360](https://qdayindex.com/learn/bip-360/) está en borrador, y hay un [diseño con firmas SHRINCS](https://www.tftc.io/shrincs-bitcoin-quantum-resistant-spending-path-design-poinsot). Sin fecha de activación.
- [BNB Smart Chain](https://www.cryptotimes.io/2026/12/17/bnb-chain-brings-post-quantum-signatures-to-testnet-on-dec-21-ahead-of-its-own-timeline/): red de pruebas el 21 de diciembre.
- Solana y [USDC](https://thecryptobasic.com/2026/12/15/usdc-issuer-circle-targets-march-31-2027-to-secure-critical-keys-against-quantum-computing-attacks/): primeros hitos el 31 de marzo de 2027.
- [Hyperliquid](https://cointelegraph.com/news/hyperliquid-post-quantum-technical-proposal-q1-2027): propuesta técnica en el primer trimestre de 2027.

Como caso aparte describe Hedera, que usa un hashgraph en lugar de una cadena de bloques. Sus cuentas tienen un identificador independiente de la clave, así que se puede rotar la clave sin mover fondos. Su [hoja de ruta](https://bsc.news/post/hedera-hbar-quantum-roadmap-2027) prevé claves ML-DSA-87 y todos los componentes poscuánticos en 2027.

En España, el [4,8 % de la población](https://www.eldiariodemadrid.es/articulo/economia/48-espanoles-invierte-criptoactivos-mayoria-mantiene-como-parte-menor-cartera/20250910114632109166.html) tenía criptoactivos en 2021, según el Banco de España. El autor ve razonable que la CNMV pida a los proveedores autorizados bajo MiCA información sobre su exposición y sus planes.

Recomienda a los tenedores no dejar saldo en direcciones que ya hayan firmado, migrar cuando cada red lo permita, preguntar a su plataforma por sus planes y desconfiar de los mensajes que pidan una «migración cuántica».

En una frase: la cadena de bloques resiste al ordenador cuántico, pero las firmas que prueban la propiedad de los fondos no, y cada red prepara su migración a ritmos distintos.

---
