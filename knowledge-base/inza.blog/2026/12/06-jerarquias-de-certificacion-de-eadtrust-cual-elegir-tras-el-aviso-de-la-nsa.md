# Jerarquías de certificación de EADTrust: cuál elegir tras el aviso de la NSA

Post: <https://inza.blog/2026/12/06/jerarquias-de-certificacion-de-eadtrust-cual-elegir-tras-el-aviso-de-la-nsa/>

Fecha: 2026-12-06

EADTrust, prestador cualificado, recomienda pedir los certificados desde sus jerarquías RSA de 4.096 bits y ECC P-384, y evitar las de ECC P-256 salvo por compatibilidad. Las de RSA 2048 están retiradas de producción. El motivo es el [aviso de la NSA](https://inza.blog/2026/12/03/de-la-criptografia-poscuantica-a-la-posia-la-alerta-de-la-nsa-y-de-las-grandes-tecnologicas/) de diciembre de 2026 y el [anuncio de Chrome](https://bleepingcomputer.com/news/security/google-chrome-to-block-ecdsa-p-256-ca-certs-amid-cryptography-warnings) de dejar de confiar en CA con claves P-256 desde el 15 de marzo de 2027.

Las 13 raíces de 2019 cubren certificados cualificados, web DV/OV y web EV/PSD2, y figuran en la lista de confianza española.

La norma [ETSI TS 119 312 V2.1.1](https://www.etsi.org/deliver/etsi_ts/119300_119399/119312/02.01.01_60/ts_119312v020101p.pdf):

- No permite emitir certificados con RSA de menos de 3.000 bits después de 2026. En España, el CCN ha ampliado su uso hasta el 31 de diciembre de 2027.
- Recomienda RSA de 3.072 y 4.096 bits y ECDSA sobre P-256, P-384 y P-521.
- Para una validez más allá de 2030, pide esquemas híbridos o poscuánticos.

La [hoja de ruta del CCN](https://www.ccn.cni.es/index.php/es/docman/documentos-publicos/boletines-pytec/531-hoja-de-ruta-de-la-transicion-a-criptografia-postcuantica-en-espana/file) fija el 31 de diciembre de 2030 para migrar las PKI.

En una frase: EADTrust recomienda RSA 4.096 y ECC P-384 como paso intermedio hacia la criptografía poscuántica.

---
