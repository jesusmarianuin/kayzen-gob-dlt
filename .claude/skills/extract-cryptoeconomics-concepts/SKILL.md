---
name: extract-cryptoeconomics-concepts
description: Recorre una carpeta de fuentes (repositorios, webs descargadas, documentación) y redacta un documento con los conceptos generales de criptoeconomía que esas fuentes explican, tal como los explican. Usar cuando se pida sacar, recoger o resumir los conceptos de criptoeconomía que aparecen en una carpeta.
---

# Extraer conceptos de criptoeconomía de una carpeta

El usuario indica una carpeta de fuentes. El objetivo es un documento educativo con los conceptos de criptoeconomía que esas fuentes explican, para alguien que quiere aprender qué es la criptoeconomía.

Invocar esta skill autoriza a leer la carpeta indicada, todo lo que contiene y la carpeta de destino.

## Qué se busca y qué no

Se buscan conceptos generales de criptoeconomía: definiciones, vocabulario, técnicas, mecanismos y formas de diseñar un sistema criptoeconómico. Por ejemplo: qué es la criptoeconomía, tokenomics, max supply, emisión, quema, inflación, compatibilidad de incentivos, punto de Schelling, ataques Sybil, colusión, bienes públicos o financiación cuadrática.

No se busca la economía particular del proyecto de las fuentes. Que una web de Ethereum explique las recompensas de sus validadores o la emisión de ETH no es un concepto general. Solo cuenta si la fuente explica el concepto en sí, aunque use su propio caso como ejemplo.

Cada concepto se recoge con la explicación que da la fuente. No se completa, no se corrige y no se sustituye por lo que uno sabe del concepto. Si la fuente solo da una frase, el concepto lleva una frase.

Si las fuentes no explican ningún concepto, el documento lo dice en una línea y no lleva nada más.

## Etapas

Trabaja por etapas y no intentes sacarlo todo de golpe. Lee el contenido completo de lo que localices, no te quedes en los resultados de la búsqueda.

### 1. Entender las fuentes

Lee el README o la portada de cada subcarpeta para saber qué es cada fuente. Decide dónde puede haber explicaciones de criptoeconomía (webs divulgativas, glosarios, documentación, whitepapers) y dónde casi seguro no (librerías criptográficas, clientes, tooling).

En webs con traducciones, revisa solo el idioma original, normalmente el inglés. Ten en cuenta que hay textos fuera de los `.md`, por ejemplo glosarios y páginas en ficheros `.json` de internacionalización.

### 2. Localizar

Busca con palabras base en el idioma de las fuentes, en todas las subcarpetas y no solo en las que parecen relevantes. Para buscar, usa un script de Python: en este entorno `grep` es `ugrep` y falla con patrones largos.

Términos base en inglés, como punto de partida:

- cryptoeconomic, crypto-economic, tokenomics, token design, token engineering
- mechanism design, game theory, Nash, equilibrium, Schelling
- incentive, incentive compatible, rational actor, economically rational
- max supply, fixed supply, capped supply, circulating supply, total supply
- issuance, emission, burn, inflation, deflation, monetary policy, sound money
- store of value, medium of exchange, unit of account, velocity
- stake, bond, deposit, collateral, slashing, penalty, reward
- cost of attack, economic security, economic finality
- sybil, collusion, bribery, griefing, tragedy of the commons
- public goods, quadratic funding, quadratic voting, governance token, utility token
- vesting, airdrop, token distribution, bonding curve, liquidity mining, stablecoin

Ordena los ficheros por número de coincidencias y separa las menciones de paso de las explicaciones.

### 3. Extraer

Lee completas las secciones donde se explica cada concepto. Anota la explicación de la fuente y la ruta del fichero. Descarta lo que solo nombra el concepto sin explicarlo y lo que es economía particular del proyecto.

### 4. Confirmar antes de escribir

Antes de escribir, propone al usuario en pocas líneas la ruta de destino y la lista de conceptos encontrados, y espera su aprobación.

Ruta de destino por defecto: `knowledge-base/concept-topics/cryptoeconomics/concepts-in-<fuente>-sources/<AAAA-MM>-repository-snapshot/cryptoeconomics-concepts-review.md`. El nombre no debe dar a entender que el documento trata la economía del proyecto de las fuentes.

### 5. Redactar

El documento contiene solo los conceptos. No es un informe de la búsqueda: nada de qué repositorios se revisaron, conclusiones, "lo que falta" ni otros restos del análisis.

Estructura:

- Título y una frase de introducción que diga que son los conceptos de criptoeconomía que aparecen en esas fuentes, con la explicación que dan.
- Una sección por concepto o por grupo de conceptos muy relacionados, empezando por la definición de criptoeconomía si existe.
- Al final de cada sección, una línea "Fuente:" o "Fuentes:" con enlaces relativos al fichero de origen.

Idioma y formato:

- Explicaciones en español, siguiendo las normas de Markdown de [AGENTS.md](../../../AGENTS.md).
- Cada término en inglés lleva su traducción entre paréntesis la primera vez que aparece en un título y en el texto, por ejemplo "Schelling point (punto de Schelling)".
- Comprueba al terminar que todos los enlaces relativos llevan a ficheros que existen.
